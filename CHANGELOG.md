# Changelog

All notable changes to **Vibe Security Rules** are documented in this file.

## [2.1.0] - documentation update

### Added

- **README.md** — a one-page guide for buyers: what each file is, the
  three ways to use the pack (agent skill, Cursor/Windsurf drop-in,
  Claude Code `CLAUDE.md`), how to run the self-check, and the pack's
  notes and limits in one place.
- `references/cursor-rules.mdc` now states its install location
  (`.cursor/rules/`) at the top of the file.

No rule content changed in this release.

## [2.0.0] - 2026-11-30

### Added

- **Four new security rules (Rules 9–12)** synchronized across `SKILL.md`,
  `references/cursor-rules.mdc`, and `references/claude-code-rules.md`, with
  mandatory requirements separated from `Recommended hardening` and explicit
  permitted boundaries:
  - **Rule 9 (`getUser()` server-side revalidation):** Requires
    `supabase.auth.getUser()` (fail-closed on `error || !user`, no fail-open
    fallback to `getSession()`) on every server-side auth, data, and
    `middleware.ts` path; documents the permitted browser UI `getSession()`
    boundary, raw `Authorization: Bearer` `getUser(token)` handling,
    `@supabase/ssr` `getAll`/`setAll` (`try/catch` in Server Components +
    middleware refresh), and a boundary note on `getClaims()` (`RS256`/`ES256`
    local JWKS verification vs `HS256` Auth-server fallback).
  - **Rule 10 (Views & `SECURITY DEFINER` functions):** Enforces PostgreSQL 15+
    `security_invoker = true` (with explicit `revoke`/`grant`) or non-exposed
    `private` schema isolation with revoked client privileges (noting that
    `FORCE ROW LEVEL SECURITY` does not restrict `BYPASSRLS` owners and that
    `service_role` does not bypass PostgREST's exposed-schema allowlist);
    forbids exposing private materialized views; establishes `SECURITY INVOKER`
    as the default for functions; defines the five-point lockdown for
    genuinely required `SECURITY DEFINER` functions; recommends Supabase
    Database Linter checks (`security_definer_view`,
    `function_search_path_mutable`, `materialized_view_in_api`).
  - **Rule 11 (Server-side upload validation):** Requires platform-aware size
    caps (application + gateway/streaming protection without hardcoding a
    single host threshold as the rule itself), strict 3-way matching across
    dot-separated original extension (normalizing `.jpg`/`.jpeg`), non-empty
    declared MIME, and server-side magic bytes (`file-type` v17+), complete
    error handling (malformed multipart parsing, truncated-file sniffing, image
    decoding), bounded `sharp` image re-encoding with metadata stripping,
    random server-generated storage keys, dedicated attachment contracts for
    non-image documents such as PDFs, safe download headers (`nosniff`, and
    `attachment` for non-reencoded files), and optional cumulative per-user
    storage quotas under `Recommended hardening`.
  - **Rule 12 (Lockfiles, frozen installs, package verification, and audit
    gating):** Requires committing matching lockfiles (npm, pnpm, Yarn, Bun
    `bun.lock`/`bun.lockb`), frozen CI installs without fallback, pre-install
    package authenticity verification against slopsquatting/typosquatting
    (noting that both `@scope/pkg` and `@scope%2Fpkg` work on the npm
    `/downloads/point/` endpoint), and chained (`&&`) `high`/`critical` audit
    gating without `|| true` swallowing (including the Yarn 1 Classic
    `yarn audit --level` display-only caveat); places `--ignore-scripts`,
    `save-exact`, lockfile diff review, and Dependabot/Renovate under
    `Recommended hardening`.
- **Four new pre-launch self-check tests (Tests 9–12)** in
  `references/self-check.md`, expanding the owner-run checklist from 8 to 12
  self-contained tests.
- **Evaluation suite (`EVALS.md`, version `v2-evals-2`) and execution guide
  (`RUNBOOK.md`):** 39 offline evaluation cases (20 violation, 19 safe)
  covering Rules 1–12, including targeted coverage expansion cases C31–C39
  (Bearer token auth, fail-open `getSession()` fallback, exposed materialized
  views, unpinned `search_path` with existing `auth.uid()`, non-exposed
  `private` views via direct database connections, SVG inline XSS, compliant
  PDF attachment uploads, unverified lookalike package adoption, and Bun
  frozen installs with dev-only low advisories).

### Changed

- Updated `SKILL.md` frontmatter (`description`, `when_to_use`), added Rule 6
  cross-reference `(via getUser(), see rule 9)`, expanded `Final self-review`
  from 8 to 12 items, and updated `Reviewing a project that already exists` to
  cover all 12 tests, 12 rules, and updated remediation ordering.
- Updated `references/cursor-rules.mdc` (`description`, expanded `globs` to
  cover `package.json`, `.gitignore`, `.npmrc`, and `.github/workflows/*.yml` /
  `*.yaml`, Rule 6 cross-reference, Rules 9–12, and 12-item self-review).
- Updated `references/claude-code-rules.md` (Rule 6 cross-reference, Rules
  9–12, and 12-item self-review).
- Updated `references/self-check.md` title ("The 15-Minute Pre-Launch
  Self-Check"), intro, prerequisites, and remediation priority order
  (`2, 4, 12` → `1, 5, 6, 9, 10` → `3, 11` → `7, 8`).

### Verification & Scope Notes

- Component- and engine-level checks behind v2 wording covered PostgreSQL
  16.4/19.0 WASM (`security_invoker`, materialized view DDL errors,
  `BYPASSRLS` vs `FORCE RLS`, empty `search_path`), `file-type`/`sharp`/ExifTool
  metadata stripping and error paths, `@supabase/auth-js` `RS256`/`ES256` vs
  `HS256` `getClaims()` branches (with stubbed Auth responses), Yarn 1 audit
  exit-code logic, npm `/downloads/point/` scoped URL behavior, and shell
  control-flow gating.
- Environment-dependent behaviors — including live hosted Supabase instance
  ACLs, real user deletion/revocation across Auth server versions, live
  Next.js `tsc`/`next build`, host-specific request-body limits (such as
  Vercel's documented defaults), live registry audit exit matrices across all
  package managers, and full 39-case isolated Agent evaluation runs — were not
  executed against live external infrastructure and are documented as
  deployment-specific verification boundaries rather than observed facts.

## [1.0.0]

### Added

- Initial release of Vibe Security Rules with Rules 1–8 (`SKILL.md`), drop-in
  templates (`references/cursor-rules.mdc`, `references/claude-code-rules.md`),
  and the 8-test pre-launch self-check (`references/self-check.md`).
