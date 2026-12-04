# Vibe Security Rules — Next.js + Supabase + Stripe

Twelve security rules that stop your AI coding agent from shipping the
classic AI-built-app holes: wide-open Supabase RLS policies, service-role
keys in the browser, public storage buckets, uncapped AI API endpoints,
unverified webhooks, sessions trusted without server-side revalidation,
views and functions that silently bypass RLS, uploads accepted on
filename alone, and an unverified dependency tree.

## Where this fits — three steps

1. **Building something new?** These free rules (this repo) keep your
   agent from writing the holes in the first place.
2. **Already shipped?** Run the free offline checker on your own SQL —
   it runs 100% in your browser, nothing is uploaded:
   https://shisanyue950901-beep.github.io/security-checkup/selfcheck.html
   Prefer a local, scriptable run? The same audit as a CLI (offline,
   with generated fix SQL and a two-user retest checklist):
   https://github.com/shisanyue950901-beep/bremta-rls-audit
3. **Checker found something, or you want the full sweep?** The paid
   companion on Agensi, *Vibe Security Auditor's Kit*, adds the live
   `pg_policies` sweep, F1–F6 fix migrations that don't break guest or
   staff flows, a CI gate, and a two-user re-check runbook. Short on
   time? A human Quick Check (USD 99) is at
   https://shisanyue950901-beep.github.io/security-checkup/deal-ready/

## What's inside

| File | What it is |
|---|---|
| `SKILL.md` | The twelve rules, each with a BAD/GOOD code example, a final self-review checklist, and guidance for reviewing an existing project. |
| `references/cursor-rules.mdc` | The same rules as a drop-in Cursor / Windsurf rules file. |
| `references/claude-code-rules.md` | The same rules as a drop-in `CLAUDE.md` template for Claude Code. |
| `references/self-check.md` | A 15-minute pre-launch self-check: twelve quick tests you run on **your own app** before you ship. |
| `EVALS.md` | The verification test suite — worked examples that check whether an agent actually follows the rules. |
| `RUNBOOK.md` | How to run the verification suite and read its results. |
| `CHANGELOG.md` | What changed in each version. |

## How to use it — pick one

**As an agent skill (Agensi / Claude-style skills):** install the pack as
provided; the agent loads `SKILL.md` automatically when you build, edit,
or review a Next.js + Supabase app, add auth, payments, uploads, or AI
endpoints, or ask for a security review.

**With Cursor or Windsurf:** copy `references/cursor-rules.mdc` into your
project's `.cursor/rules/` directory (create it if needed). The rules
stay always-on for the project.

**With Claude Code:** copy `references/claude-code-rules.md` into your
project root as `CLAUDE.md`, or merge its rules section into your
existing `CLAUDE.md`. Claude Code reads it automatically.

**Just want to check an app you already built?** Open
`references/self-check.md` and run its twelve tests against your own app.
You need your app's URL, your Supabase project's public `anon` key (public
by design), dashboard access, and two disposable test accounts. If a test
comes back "bad", fix that item before you take payments.

## Notes and limits — read this part

- **Your own apps only.** The self-check is written for apps you own or
  are authorized to test. Do not run its tests against third-party apps.
- **Rules guard new code; they cannot audit the past.** Prompt rules shape
  what your agent writes next. They cannot verify policies you configured
  in the Supabase dashboard, and they cannot find a key that was committed
  to git history weeks ago. The self-check covers part of that gap; a
  project about to take real money still deserves a one-time human review.
- **Stack-specific.** The examples are Next.js + Supabase + Stripe. The
  principles generalize, but the code samples assume this stack.
- **Nothing here phones home.** The pack is plain text files; it makes no
  network calls and collects nothing.

## Version

See `CHANGELOG.md`. Current version: 2.0 (2026-11-30) — twelve rules,
twelve self-check tests, verification suite included.
