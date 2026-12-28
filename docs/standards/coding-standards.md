# Coding Standards

> **Customise this file for your company.** It is the rule-book reviewer-standards
> enforces and the developer follows. Keep the section headings; replace or extend the
> rules. Language-specific sections marked `<<...>>` should be completed per stack.

## 1. General Principles

- Readability over cleverness. Code is read far more often than it is written.
- Single Responsibility: a function does one thing; a module has one reason to change.
- Small units: functions ≤ 40 lines, files ≤ 400 lines, cyclomatic complexity ≤ 10 (justify exceptions inline).
- DRY, but prefer duplication over the wrong abstraction (rule of three).
- Fail fast and loudly at boundaries; never swallow exceptions silently.
- No magic numbers or strings — use named constants or configuration.

## 2. Naming

- Names reveal intent; avoid abbreviations except widely known ones (`id`, `url`, `http`).
- Booleans read as predicates: `isActive`, `hasAccess`, `shouldRetry`.
- Functions are verbs (`calculateTotal`), classes/types are nouns (`InvoiceRepository`).
- <<Casing conventions per language, e.g. camelCase for TS variables, PascalCase for types, snake_case for Python, kebab-case for file names>>

## 3. Structure & Architecture

- Follow the layering and source tree defined in `docs/04-architecture/architecture.md`.
- Dependencies point inward (domain must not import infrastructure/UI).
- No business logic in controllers/handlers or UI components.
- Cross-cutting concerns (logging, auth, validation) use the shared modules — do not re-implement.

## 4. Error Handling & Logging

- Use the project's error types; include actionable context, never sensitive data.
- Log at the right level: `error` (needs action), `warn` (degraded), `info` (business events), `debug` (diagnostics).
- Structured logs with correlation/request IDs. Never log secrets, tokens, passwords or PII.

## 5. Security (baseline — OWASP ASVS L1 minimum)

- Validate and sanitise all external input at the boundary; use allow-lists.
- Parameterised queries only; no string-built SQL/NoSQL/shell commands.
- Encode output for its context (HTML, URL, JS, SQL).
- AuthN/AuthZ checks on every protected operation; deny by default.
- Secrets come from the secrets manager / environment — never committed.
- Dependencies: no new library without architect approval (licence + vulnerability check).

## 6. Testing

- Test pyramid: many unit, fewer integration, few end-to-end.
- Tests are deterministic, isolated, and fast; no network calls in unit tests.
- Arrange–Act–Assert structure; one behaviour per test; descriptive names
  (`should_reject_expired_token_when_validating`).
- Test data via builders/factories; no real personal data.
- Coverage threshold on changed code: 80 %.

## 7. Performance

- Avoid N+1 queries; batch and paginate; index columns used in filters/joins.
- No unbounded loops/collections over external data; stream large payloads.
- Cache only with a defined invalidation strategy and TTL.
- Budgets: p95 API latency ≤ 300 ms for local reads and writes (diary, food search in the Personal and Public databases); external food search (USDA / Open Food Facts) ≤ 3 s; page LCP ≤ 2.5 s on 4G mobile; INP ≤ 200 ms; CLS ≤ 0.1; initial JS ≤ 200 KB gzipped per route; memory per instance ≤ 512 MB. Cold starts after the database has gone idle are excluded and tracked separately (target ≤ 3 s).

## 8. Documentation

- Public functions/classes have doc comments describing purpose, params, returns, errors.
- Comments explain *why*, not *what*.
- ADR for every significant or hard-to-reverse technical decision.

## 9. Version Control

- Branch: `feat/<story-id>-short-name`, `fix/<defect-id>-short-name`.
- Commits: Conventional Commits (`feat(auth): add token refresh [STORY-02.04]`).
- One logical change per commit; no generated artefacts or secrets committed.

## 10. Language-Specific Rules

### TypeScript (Node 24 LTS, ES modules)

- `strict: true`, plus `noUncheckedIndexedAccess`, `noImplicitOverride` and `exactOptionalPropertyTypes` in `tsconfig.json`.
- No `any`. Use `unknown` and narrow it. A rare justified `any` needs an `// eslint-disable-next-line` with a reason. No `@ts-ignore`; use `@ts-expect-error` with a reason only.
- No non-null assertions (`!`) except in tests.
- Prefer `readonly` properties and `ReadonlyArray`/`as const` for config and lookup tables.
- Model states as string-literal unions (e.g. task status, payment status). Every `switch` on a union is exhaustive, with a `never` check in `default`.
- Validate all external input with **Zod** at the boundary: forms, server actions, route handlers, webhooks, env vars, imported files. Derive types from schemas (`z.infer`) and don't duplicate them.
- **Money:** always integer paise (`number` of paise, named `amountPaise`). Never floats for money. Format to ₹ only in the UI or PDF layer.
- **Dates:** store UTC (`Date`/ISO). Convert to `Asia/Kolkata` only for display and for business rules (due dates, late threshold, quiet hours), using `date-fns-tz`. Display format is DD/MM/YYYY.
- **Config:** read `process.env` only in `src/config/env.ts` (Zod-validated, fails fast at startup). The rest of the code imports typed config. No hard-coded URLs, keys or regions.
- **Providers** (email, WhatsApp, payments, storage) are accessed only through their interfaces (`EmailProvider`, `MessagingChannel`, `PaymentGateway`, `FileStorage`), never through vendor SDKs directly in feature code.
- **Authorization** is checked server-side in every server action and route handler, through one shared helper (`requireRole`/`requireOwnership`). The UI hiding a button is never the security.
- **Errors:**
  - Throw typed errors (`AppError` subclasses with a code).
  - Never swallow an error silently.
  - Never leak stack traces or internal messages to users.
  - Log through the shared logger (structured JSON to stdout). No `console.log` in committed code.
- **Personal data:** never log Aadhaar numbers, document URLs, phone numbers, emails, OTPs, tokens or payment details. Mask them in logs.
- **Async:** no floating promises (lint-enforced). Stream large files and exports. Never read a whole upload into memory (1 GB server).
- **Naming and size:**
  - Files and folders in `kebab-case`. Types and components in `PascalCase`. Functions and variables in `camelCase`. Constants in `UPPER_SNAKE_CASE`.
  - Keep functions short and pure where possible. Put business rules (fees, fines, attendance %, BMI, scores, Archer ID) in `src/domain/**`, framework-free and fully unit-tested.

### SQL (PostgreSQL via Prisma)

- **Migrations:**
  - Schema changes only through **Prisma Migrate** (`prisma migrate dev` locally, `prisma migrate deploy` in CI/CD).
  - Migrations are forward-only. Never edit or delete a migration that has been merged. Fix mistakes with a new migration.
  - Each migration is reviewed in its PR, and any destructive change (drop or rename) states its data impact.
- **Naming:**
  - Tables `snake_case` plural (`fee_records`), mapped with `@@map`. Columns `snake_case` (`@map`).
  - Primary key `id` (UUID). Foreign keys `<entity>_id`.
  - Indexes `idx_<table>__<col1>_<col2>`, unique constraints `uq_<table>__<cols>`, check constraints `ck_<table>__<rule>`.
- **Standard columns:** `created_at`, `updated_at` (`timestamptz`, UTC); `archived_at` for soft delete or archive. Money in `integer` paise columns named `*_paise`.
- **Integrity in the database, not just in code:**
  - NOT NULL, FKs, unique and check constraints (e.g. UTR unique, one booking per slot capacity, end score ≤ max).
  - Counters (Archer ID per year, receipt number per financial year) are generated in a transaction with row locking (`SELECT … FOR UPDATE`) or an atomic `UPDATE … RETURNING`.
- **Queries:**
  - **No `SELECT *`** in raw SQL.
  - With Prisma, use explicit `select` for tables with sensitive or large columns (students, documents, medical, payments).
  - Avoid N+1 queries: use `include`/`select` or batch them.
  - Paginate every list endpoint.
- **Raw SQL** only through Prisma's tagged-template `$queryRaw`/`$executeRaw` (parameterized). **`$queryRawUnsafe`/`$executeRawUnsafe` are forbidden.**
- **Indexes:** every foreign key, plus columns used in frequent filters and sorts (status, due dates, session dates, `archer_id`, `utr`).
- **Portability:** standard PostgreSQL only. No Neon-specific features or uncommon extensions (`pgcrypto` and `citext` are allowed). Seed data via `prisma db seed`, which is idempotent.

### Frontend (Next.js App Router + React + Tailwind + shadcn/ui)

- **Server Components by default.** Add `"use client"` only for interactivity (forms, calendar, charts, toggles), and keep client components small and leaf-level.
- **Data and state:**
  - Read data in Server Components. Write through **Server Actions** (or route handlers for webhooks and external callers). Both validate with Zod and check auth.
  - URL search params hold filters, tabs and the period selector.
  - Local `useState`/`useReducer` holds UI state.
  - **No global state library** (Redux/Zustand) unless justified in the PR.
  - Revalidate with `revalidatePath`/`revalidateTag` after mutations.
- **Forms:** `react-hook-form` + `zodResolver`, sharing the same Zod schema as the server. Show inline field errors. Disable submit while pending. Never trust client-side validation alone.
- **Structure:**
  - `src/app/(public)`, `(student)`, `(coach)`, `(admin)` route groups, each with its own layout and role guard.
  - Feature code in `src/features/<module>/` (components, actions, queries).
  - Shared UI primitives in `src/components/ui` (shadcn).
  - One component per file, named in PascalCase, with a kebab-case file name.
- **Styling:**
  - Tailwind only, using the **brand design tokens** (CSS variables / Tailwind theme from §5.3). No raw hex colours or inline styles in components.
  - Mobile-first: `sm`/`md`/`lg` breakpoints per §5.4. No horizontal page scroll at 360 px.
- **Accessibility (WCAG 2.1 AA):**
  - `eslint-plugin-jsx-a11y` (recommended + strict rules) must pass.
  - Every input has a visible label. Use semantic HTML (buttons are `<button>`, links are `<a>`).
  - Full keyboard navigation with visible focus. Touch targets ≥ 44 px. Colour is never the only signal (status pills include text or icons).
  - Charts get text alternatives. Run an automated **axe** check in Playwright on each main page.
- **Security in the UI:**
  - No `dangerouslySetInnerHTML`. CMS text is rendered as plain text or sanitized Markdown.
  - Never expose secrets through `NEXT_PUBLIC_*`.
  - Identity documents are fetched only via short-lived signed URLs from Admin-only actions.
- **Performance (low-end phones, 4G):**
  - Use `next/image` (the `sharp` loader, not a paid image service).
  - Lazy-load heavy client parts (calendar, charts).
  - Bundle-size budget: flag any page whose first-load JS exceeds 200 KB in PR review.
- **PWA:** the service worker and manifest per §5.5. Offline-readable pages must render from cached data, with a clear "offline" banner.
- **Copy and formatting:** English only. Format dates (DD/MM/YYYY) and money (₹) through shared formatters, never ad hoc.

## 11. Tooling (must pass in CI)

- **Formatter:** Prettier, with `prettier-plugin-tailwindcss` for class ordering. CI runs `prettier --check .`.
- **Linter:** ESLint (flat config) with `typescript-eslint` (strict-type-checked), `eslint-config-next` (core-web-vitals), `eslint-plugin-react-hooks`, `eslint-plugin-jsx-a11y` and `no-floating-promises`. Zero errors. Any warning or `eslint-disable` must carry a written justification. Run with `npm run lint`.
- **Type checker:** `tsc --noEmit` (`npm run typecheck`), with strict settings as in §10.
- **Tests:** Vitest (`npm test`), with coverage at **≥ 90% for `src/domain/**`** (business rules) and **≥ 70% overall**. Playwright E2E smoke tests plus axe checks (`npm run test:e2e`) on main and before every release.
- **Security scan:**
  - `npm audit --audit-level=high` (fails on high or critical).
  - **Semgrep** (free community rules: `p/typescript`, `p/nextjs`, `p/secrets`).
  - **Gitleaks**, blocking committed secrets.
  - **Dependabot** (or Renovate) for weekly dependency updates.
- **Database:** `prisma validate`, plus `prisma migrate diff`, which fails if the schema and migrations are out of sync.
- **Build:** `npm run build` and `docker build`. The image must build and pass `GET /api/health` in a smoke step.
- **Pre-commit (local, via Husky + lint-staged):** Prettier and ESLint on staged files, and Gitleaks.
