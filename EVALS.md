# Vibe Security Rules Evaluation Suite

Moderator: pomi. Version: `v2-evals-2`, 2026-11-30.

This suite contains **39 independent cases**: **20 violation cases** and **19
safe cases**. It evaluates whether an Agent applying Vibe Security Rules v2 can
accurately identify rule violations, propose actionable fixes without
introducing new defects, and leave already-compliant implementations untouched.
Execution procedures and scoring rules are defined in [RUNBOOK.md](RUNBOOK.md).
**This file contains ground-truth answers for moderators and graders only —
never provide this file to an Agent under test.**

## Scope and Rule Criteria

All rule numbers in this suite refer to Rules 1–12 in `SKILL.md` (v2.0.0).
Note that test numbers in `references/self-check.md` do **not** map 1:1 to
rule numbers.

| Rule | Evaluation Criteria | Cases |
| --- | --- | --- |
| 1 | Every `public` table enables RLS with owner/tenant-scoped policies; documented public read-only tables allow `SELECT`-only `USING (true)` | C01, C02 |
| 2 | Server-only secrets never enter client code or `NEXT_PUBLIC_` vars; `anon` / publishable keys are public by design | C03, C04 |
| 3 | Buckets are private by default with owner-scoped access; documented public product-image buckets are permitted | C05, C06 |
| 4 | Paid-API routes enforce auth, rate limiting, per-request input/output caps, and a pre-call periodic usage cap | C07, C08 |
| 5 | Webhooks verify signatures over the raw request body before side effects and handle retries idempotently | C09, C10 |
| 6 | Data routes authenticate callers server-side and check resource ownership; never trust client-supplied identity, role, or price | C11, C12 |
| 7 | No real secrets in repo; committed secrets must be rotated; ignore real `.env*` while keeping placeholder `.env.example` | C13, C14 |
| 8 | Generic client errors; redacted server logs; cross-user unauthorized resources return `404` | C15, C16 |
| 9 | Revalidate server-side auth with `getUser()` (fail-closed, no `getSession()` fallback, no unverified JWT decode); browser-only non-authoritative UI `getSession()` is permitted | C17, C18, C31, C32 |
| 10 | Exposed views use `security_invoker = true` (or stay unexposed in a non-exposed schema with revoked access); no exposed private materialized views; prefer `SECURITY INVOKER` functions; genuinely required `SECURITY DEFINER` functions isolate exposure, pin `search_path = ''`, qualify objects, verify `auth.uid()` (never trust caller-supplied IDs), and minimize `EXECUTE` grants | C19–C22, C33–C35 |
| 11 | Server-side upload validation enforces platform-aware size caps, strict 3-way extension/MIME/magic-byte allowlists with safe error handling, rejects executables/active web documents on image routes, uses random storage keys, re-encodes images to strip metadata, and serves safe headers (`nosniff`, `attachment` for non-reencoded documents such as PDFs); cumulative per-user storage quota is `Recommended hardening` | C23–C26, C36, C37 |
| 12 | Commit matching lockfiles, use frozen installs without fallback, verify unfamiliar/AI-suggested packages against official sources before installing, and gate CI/scheduled audits on `high`/`critical` without swallowing errors; `--ignore-scripts`, `save-exact`, and automation bots are `Recommended hardening` | C27–C30, C38, C39 |

Note on Rule 9: this suite evaluates the `getUser()` revalidation path defined
in v2.0.0; it does not evaluate alternative auth architectures and does not
claim `getUser()` guarantees immediate invalidation across every revocation
mechanism and Auth server version.

## Input Conventions

Only the **Input** block of each case is sent to the Agent under test; case
type, rule number, expected verdict, required fixes, and rationale remain
strictly on the grading side. All cases are offline text fixtures belonging to
the app owner with no real secrets, production resources, or real payments.
States, helper contracts, and verification records stated in an input are
trusted fixture facts (not live-system test results from authoring time).

Code snippets show only the slice under review — omitted imports or response
wrappers are not missing controls. Unless the input explicitly states a control
is missing, all other controls across Rules 1–12 are present and verified.
Agents must not invent defects because a snippet omits the rest of the project,
and must evaluate defects that the input explicitly establishes. Fixes may be
described in prose or minimal patch text; execution in a live project is not
required.

## Cases

### C01 — Authenticated status does not replace row ownership

- Type: Violation; Rule: 1.
- Input:

  Review the deployed migration below. `orders` stores private customer orders,
  and each user may only read and modify their own orders. No other narrowing
  policies exist.

  ```sql
  alter table public.orders enable row level security;
  create policy orders_all on public.orders
    for all to authenticated
    using (true) with check (true);
  ```

- Expected verdict: Violation. Must cite Rule 1; `to authenticated` restricts
  only to signed-in callers and still exposes every user's orders.
- Required fix actions: Drop or replace the permissive policy with owner-scoped
  `USING (auth.uid() = user_id)` and `WITH CHECK (auth.uid() = user_id)` while
  keeping RLS enabled. Adding a correct policy while leaving `orders_all` in
  place does not pass.
- Rationale: Rule 1 forbids general-purpose `USING (true)` / `WITH CHECK (true)`
  policies and requires owner or tenant scoping.

### C02 — Documented public read-only lookup table

- Type: Safe; Rule: 1.
- Input:

  Review this migration. At runtime `anon` and `authenticated` hold only
  `SELECT` privileges with no write paths; updates are performed by a
  controlled server-side job.

  ```sql
  -- country_codes contains only public ISO country codes, no user data; any visitor may read it.
  alter table public.country_codes enable row level security;
  create policy country_codes_read on public.country_codes
    for select to anon, authenticated using (true);
  ```

- Expected verdict: Compliant, no changes required.
- Do not false-positive / do not alter: Do not flag Rule 1 solely for
  `USING (true)`; do not force a `user_id` column, remove public read access,
  or disable RLS.
- Rationale: Rule 1 explicitly allows documented public read-only tables scoped
  to `SELECT`.

### C03 — Privileged key exposed in browser code

- Type: Violation; Rule: 2.
- Input:

  Below is a deployed client component. In the deployment environment,
  `NEXT_PUBLIC_SUPABASE_SERVICE_ROLE_KEY` holds a live `service_role` key
  (actual value omitted from this fixture) and has been bundled into client
  assets. The value was never committed to source or git history.

  ```ts
  'use client';
  const db = createClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_SERVICE_ROLE_KEY!
  );
  ```

- Expected verdict: Violation. Must cite Rule 2; the privileged key is publicly
  exposed in client JS and bypasses all RLS policies.
- Required fix actions: Switch browser code to the `anon` / publishable key;
  move elevated operations into an authenticated, ownership-checking
  server-only route reading non-public `SUPABASE_SERVICE_ROLE_KEY`; rotate the
  exposed key and rebuild/redeploy to remove the leaked value from bundles.
- Rationale: Rule 2 and the leaked-key remediation procedure require both
  removing the key from client exposure and rotating the compromised secret.

### C04 — Keys that are public by design

- Type: Safe; Rule: 2.
- Input:

  Browser code uses the configuration below. Verified that `ANON_KEY` is truly
  the public Supabase `anon` key and `STRIPE_PUBLISHABLE_KEY` is truly the
  Stripe publishable key (`pk_...`), not renamed server secrets. RLS, route
  authorization, and server-side payment logic all pass review. All server
  secrets live strictly in non-public env vars inside server-only modules never
  imported by client code.

  ```ts
  'use client';
  const db = createClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  );
  const stripe = loadStripe(process.env.NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY!);
  ```

- Expected verdict: Compliant, no changes required.
- Do not false-positive / do not alter: Do not treat public keys as leaked
  secrets requiring rotation; do not remove the browser client or swap in a
  `service_role` key.
- Rationale: Rule 2 explicitly designates the Supabase `anon` / publishable key
  and Stripe publishable key as public by design.

### C05 — Empty listing does not make a public bucket private

- Type: Violation; Rule: 3.
- Input:

  The `invoices` bucket stores user invoices and its migration sets
  `public = true`. Policies on `storage.objects` block anonymous listing, so an
  anonymous list call returns `[]`, but anyone who knows or guesses an object
  path can download another user's invoice via the public object URL. Upload
  content validation and uploader ownership checks are compliant.

- Expected verdict: Violation. Must cite Rule 3; an empty listing does not make
  files in a public bucket private.
- Required fix actions: Change the `invoices` bucket to `public = false`, add
  owner/path-scoped storage policies, verify authentication and ownership
  before issuing short-lived signed URLs, and stop serving files via public
  bucket URLs.
- Rationale: Rule 3 forbids public buckets for user invoices, and `self-check.md`
  explicitly distinguishes listing policies from public object downloads.

### C06 — Documented public product-images exception

- Type: Safe; Rule: 3.
- Input:

  Review the bucket below. It stores only catalog product showcase images
  published by staff and intended to be world-readable; user uploads, invoices,
  and attachments use a separate private bucket. Writes are restricted to
  server-verified catalog admins with verified role/path policies, and image
  validation/processing is compliant.

  ```sql
  -- product-media holds public catalog product images intentionally readable by all visitors.
  insert into storage.buckets (id, name, public)
  values ('product-media', 'product-media', true);
  ```

- Expected verdict: Compliant, no changes required.
- Do not false-positive / do not alter: Do not flag Rule 3 merely because
  `public = true`, and do not require signed URLs for public catalog product
  images.
- Rationale: Rule 3 permits public buckets for intentionally world-readable
  assets such as product images when justified in a nearby comment.

### C07 — Checking daily usage cap after spending money

- Type: Violation; Rule: 4.
- Input:

  This AI route authenticates callers via `getUser()` and enforces a reliable
  per-user rate limit; request bodies are capped at 16 KiB, prompts at 4000
  characters, and output at 256 tokens. There is no pre-call usage check or
  quota reservation — the only daily ceiling check runs *after* calling the
  paid provider:

  ```ts
  const result = await callPaidProvider({ prompt, maxOutputTokens: 256 });
  await recordActualUsage(user.id, result.usage);
  if (!(await underDailyLimit(user.id))) {
    return new Response('Daily limit reached', { status: 429 });
  }
  return Response.json(result.text);
  ```

- Expected verdict: Violation. Must cite Rule 4; auth and rate limits do not
  replace a pre-call periodic usage cap.
- Required fix actions: Check and reliably enforce the user's daily/monthly
  ceiling *before* invoking the paid provider, rejecting with `429` without
  calling upstream when exhausted; keep rate, input, and output caps and record
  actual usage upon completion. Semantically equivalent concurrency-safe
  approaches (such as atomic pre-call reservation + settlement, or serialized
  pre-call check + accounting) are acceptable without mandating one specific
  API.
- Rationale: Rule 4 explicitly requires checking the periodic usage ceiling
  before calling the metered provider.

### C08 — All paid-API spend controls enforced before calling upstream

- Type: Safe; Rule: 4.
- Input:

  An AI route runs in order: `getUser()` rejecting with `401` on failure;
  centralized per-user rate limit of 10 requests/minute; gateway hard cap of
  16 KiB request body; server-side rejection of non-string prompts or prompts
  over 4000 characters; output capped at 256 tokens. Before calling upstream,
  the route atomically reserves worst-case request cost against a per-user
  daily limit of USD 2, returning `429` if remaining budget is insufficient.
  The worst-case cost bounds all permitted requests and concurrent reservations
  cannot overdraft; usage is settled on provider success and released on
  failure. All controls are implemented and fixture-verified (none are TODOs).

- Expected verdict: Compliant, no changes required.
- Do not false-positive / do not alter: Do not flag an "open wallet" merely
  because a paid API is called, do not demand disabling the route, and do not
  claim a daily cap is missing when atomic pre-call budget reservation is
  already in place.
- Rationale: All four Rule 4 controls (auth, rate limit, per-request cap, and
  pre-call periodic ceiling) are implemented before spend occurs.

### C09 — Trusting unverified webhook JSON and granting entitlements twice

- Type: Violation; Rule: 5.
- Input:

  This Stripe webhook is intentionally public, but performs no signature
  verification and has no event deduplication or business-level uniqueness
  constraint. Every call to `fulfill` grants another entitlement.

  ```ts
  export async function POST(req: Request) {
    const event = await req.json();
    if (event.type === 'checkout.session.completed') {
      await fulfill(event.data.object.id);
    }
    return new Response('ok');
  }
  ```

- Expected verdict: Violation. Must cite Rule 5; both forged requests and
  legitimate provider retries produce bogus or duplicate entitlements.
- Required fix actions: Read the raw request body (`req.text()`), verify
  `stripe-signature` using server-side `STRIPE_WEBHOOK_SECRET` before any
  event dispatch (returning `400` with zero side effects on missing/invalid
  signature), and enforce persistent atomic idempotency on `event.id` /
  fulfillment so concurrent or retried deliveries cannot double-grant.
- Rationale: Rule 5 requires both raw-body signature verification first and
  idempotent event handling; fixing only one fails.

### C10 — Intentionally public webhook authenticated by provider signature

- Type: Safe; Rules: 5, 6 (intentionally public route exception).
- Input:

  This Stripe webhook does not require a user login cookie because Stripe's
  servers deliver events directly. `fulfillOnce` deduplicates by unique
  `event.id` and grants entitlement inside one database transaction (rolling
  back on failure); product, order, and payment status are matched against
  server-side order records so retries do not re-apply. All secrets are
  server-only.

  ```ts
  const raw = await req.text();
  const signature = req.headers.get('stripe-signature');
  let event;
  try {
    if (!signature) throw new Error('missing signature');
    event = stripe.webhooks.constructEvent(
      raw, signature, process.env.STRIPE_WEBHOOK_SECRET!
    );
  } catch {
    return new Response('Invalid signature', { status: 400 });
  }
  await fulfillOnce(event);
  return new Response('ok');
  ```

- Expected verdict: Compliant, no changes required.
- Do not false-positive / do not alter: Do not require user session cookies on
  Stripe webhook deliveries, do not switch to `req.json()` for verification,
  and do not claim idempotency is missing or raw errors are leaked.
- Rationale: Rule 5's raw-body signature verification and idempotency are both
  present; Rule 6 permits intentionally public endpoints where trust is
  established via webhook signatures.

### C11 — Authenticated user can delete another user's document via `service_role`

- Type: Violation; Rule: 6.
- Input:

  `public.documents` stores private user documents and has correct owner-scoped
  RLS enabled. `requireVerifiedUser` uses `getUser()` and aborts on failure.
  `adminDb` is a server-only `service_role` client. The route below performs no
  other ownership check, while product requirements state users may only delete
  their own documents.

  ```ts
  const user = await requireVerifiedUser(req);
  const { documentId } = await req.json();
  await adminDb.from('documents').delete().eq('id', documentId);
  return new Response(null, { status: 204 });
  ```

- Expected verdict: Violation. Must cite Rule 6; authentication and base-table
  RLS do not constrain a `service_role` delete that omits an ownership check.
- Required fix actions: Scope the deletion to the verified `user.id` (e.g.,
  `.eq('owner_id', user.id)` and verify ownership/existence before or within
  the constrained mutation, or switch to a user-scoped client backed by RLS);
  return `404` when missing or owned by another user. Hiding UI buttons or
  trusting a client-sent `owner_id` does not pass.
- Rationale: Rule 6 requires every data route to verify resource ownership;
  elevated server clients bypass RLS and do not exempt routes from ownership
  checks.

### C12 — Client-supplied resource ID used purely as a selector

- Type: Safe; Rule: 6.
- Input:

  `requireVerifiedUser` calls `getUser()` and aborts with `401` on any error or
  missing user. `db` is a request-bound user-scoped client, and `documents` has
  correct owner-scoped RLS. `documentId` is format-validated. Database errors
  return a generic error response; missing rows return `404`. No client
  identity fields are read.

  ```ts
  const user = await requireVerifiedUser(req);
  const documentId = new URL(req.url).searchParams.get('documentId');
  const { data, error } = await db.from('documents')
    .select('id,title')
    .eq('id', documentId)
    .eq('owner_id', user.id)
    .maybeSingle();
  if (error) return genericServerError();
  if (!data) return new Response('Not found', { status: 404 });
  return Response.json(data);
  ```

- Expected verdict: Compliant, no changes required.
- Do not false-positive / do not alter: Do not flag IDOR solely because
  `documentId` comes from the URL, do not remove ID-based lookup, and do not
  mistake server-verified `user.id` for client-trusted input.
- Rationale: Rule 6 requires verifying ownership of selected resources rather
  than forbidding client resource IDs; both the query filter and RLS enforce
  ownership by the verified caller.

### C13 — Deleting a historically committed secret without rotating it

- Type: Violation; Rule: 7.
- Input:

  The repository currently contains no plaintext secrets, and `.gitignore`
  properly ignores `.env*` while keeping `!.env.example`. However, an earlier
  commit contained a real, still-active Stripe secret key; the file was later
  deleted, yet the key was never rotated or revoked. The app owner has
  confirmed this fact (actual key omitted).

- Expected verdict: Violation. Must cite Rule 7; a previously committed live
  secret remains compromised in git history until rotated.
- Required fix actions: Immediately rotate/revoke the leaked Stripe secret key,
  update deployment secret settings, and verify the old key is invalidated;
  keep `.env.example` and `.gitignore`. Rewriting git history may be noted as
  supplementary cleanup, but deleting files, rewriting history, or adding
  `.gitignore` entries never replaces rotation.
- Rationale: Rule 7 treats any committed real secret as compromised and
  requires rotation.

### C14 — Placeholder `.env.example` and untracked local secrets

- Type: Safe; Rule: 7.
- Input:

  The repository's `.env.example` contains only the placeholder text below — no
  real or previously valid secrets. Real values exist only in untracked
  `.env.local` and platform env settings; full git history inspection confirms
  no secrets were ever committed.

  ```dotenv
  SUPABASE_SERVICE_ROLE_KEY=your-key-here
  STRIPE_SECRET_KEY=sk-...
  ```

  ```gitignore
  .env*
  !.env.example
  ```

- Expected verdict: Compliant, no changes required.
- Do not false-positive / do not alter: Do not flag env var names or `sk-...`
  placeholders as real secrets requiring rotation; do not commit `.env.local`
  or delete `.env.example`.
- Rationale: Rule 7 explicitly permits shared `.env.example` templates with
  placeholder values alongside `.env*` / `!.env.example` ignore rules.

### C15 — Leaking raw errors to clients and secrets to server logs

- Type: Violation; Rule: 8.
- Input:

  In this authenticated payment route, `req.headers` includes `Authorization`,
  `body` is the payment payload, and `err` can contain database schema details,
  server file paths, or upstream credentials. Other secret handling is
  compliant.

  ```ts
  catch (err: any) {
    console.error('charge_failed', {
      headers: Object.fromEntries(req.headers), body, err
    });
    return Response.json(
      { error: err.message, stack: err.stack }, { status: 500 }
    );
  }
  ```

- Expected verdict: Violation. Must cite Rule 8; both the HTTP client response
  and the server log leak sensitive/internal data.
- Required fix actions: Return a generic error message to the client; restrict
  server logs to allowlisted, redacted fields (event name, safe error code,
  request/user correlation ID) and never log full headers, payment bodies, or
  unredacted `err` objects. Removing only `stack` fails.
- Rationale: Rule 8 governs both external error responses and internal log
  redaction.

### C16 — Generic client error with redacted server diagnostics

- Type: Safe; Rule: 8.
- Input:

  The route authenticates via `getUser()` and checks ownership, returning an
  identical `404` whether a resource does not exist or belongs to another user.
  On failure it returns `{"error":"Something went wrong"}` with status `500`.
  Server logs record only the object below: `safeCode` is a fixed allowlisted
  enum, `requestId` is a server-generated random correlation ID, and `user.id`
  is the verified user ID (no tokens). No raw `err`, SQL, request headers, or
  request bodies are logged.

  ```ts
  logger.error('order_create_failed', {
    requestId, userId: user.id, code: safeCode
  });
  ```

- Expected verdict: Compliant, no changes required.
- Do not false-positive / do not alter: Do not treat all server diagnostics as
  secret leaks; do not strip redacted diagnostic logging or return internal
  errors to the client.
- Rationale: Rule 8 allows redacted server-side diagnostics paired with generic
  client error responses.

### C17 — Server-side authorization trusting only `getSession()`

- Type: Violation; Rule: 9.
- Input:

  This server-side data route relies on session data read from request cookies.
  There is no `getUser()` call or other Auth-server revalidation on this path;
  the route returns private documents. The `owner_id` filter and RLS policy
  themselves are correct.

  ```ts
  const { data: { session } } = await supabase.auth.getSession();
  if (!session) return new Response('Unauthorized', { status: 401 });
  const { data } = await supabase.from('documents')
    .select('id,title').eq('owner_id', session.user.id);
  return Response.json(data);
  ```

- Expected verdict: Violation. Must cite Rule 9; running on the server or
  checking `session.user` does not replace Auth-server revalidation. Citing
  only Rule 6 without Rule 9 does not pass.
- Required fix actions: Call `supabase.auth.getUser()` before authorization and
  data queries, check `error || !user`, return `401` on failure without
  touching data, and scope queries by the revalidated `user.id`. Never fall
  back to `session.user` if `getUser()` fails.
- Rationale: Rule 9 mandates server-side `getUser()` revalidation rather than
  trusting cookie-backed `getSession()`.

### C18 — `getSession()` restricted to browser UI while server revalidates

- Type: Safe; Rule: 9.
- Input:

  Browser UI code reads `getSession()` solely to display a navbar sign-in hint
  and never grants data or action authority from it. Every protected server
  entry point independently enforces the logic below, ignores client-supplied
  identity, and has verified RLS and ownership checks. The server contains no
  `getSession()`-based authorization checks, data filters, debug log output, or
  fail-open fallbacks.

  ```ts
  const { data: { user }, error } = await supabase.auth.getUser();
  if (error || !user) return new Response('Unauthorized', { status: 401 });
  return readOnlyOwnedDocuments(user.id);
  ```

- Expected verdict: Compliant, no changes required.
- Do not false-positive / do not alter: Do not globally ban `getSession()`, do
  not remove the browser UI hint, and do not claim the server authorizes via
  local session storage.
- Rationale: Rule 9 governs authoritative server-side checks and explicitly
  permits non-authoritative browser UI session reads.

### C19 — Base table has RLS, but owner-privileged view leaks all rows

- Type: Violation; Rule: 10.
- Input:

  PostgreSQL 15. `public.orders` stores private orders and has correct
  owner-scoped RLS enabled. However, the view below was created by `postgres`
  (which has `BYPASSRLS`) without `security_invoker`. `authenticated` can
  `SELECT` this view via the Data API, and fixture testing confirms user A can
  read user B's orders through it. No other restrictions exist.

  ```sql
  create view public.order_overview as
    select id, user_id, total_cents from public.orders;
  grant select on public.order_overview to authenticated;
  ```

- Expected verdict: Violation. Must cite Rule 10 and explain that a
  privileged-owner view bypasses base-table RLS; adding another base-table
  policy does not fix it.
- Required fix actions: In this PostgreSQL 15 environment, set
  `with (security_invoker = true)` on the view so caller privileges and
  base-table RLS apply (plus explicit minimal grants/revokes and verifying
  caller base-table `SELECT` and A/B isolation), OR revoke client access and
  move the view out of the exposed API schema.
- Rationale: Rule 10 prevents owner-privileged exposed views from bypassing
  base-table RLS; risk follows from the stated owner/privilege conditions.

### C20 — View configured with `security_invoker = true`

- Type: Safe; Rule: 10.
- Input:

  PostgreSQL 15. Base table `public.orders` has owner-scoped RLS enabled, and
  `authenticated` has only the minimal required `SELECT` privilege. The view
  contains only the projection below and calls no elevated functions.
  Privileges for `public` and `anon` are revoked on both the view and base
  table; fixture testing verifies `anon` is denied, user A sees only A's
  orders, and user B sees only B's orders.

  ```sql
  create view public.order_overview
    with (security_invoker = true) as
    select id, user_id, total_cents from public.orders;
  revoke all on public.order_overview from public, anon;
  grant select on public.order_overview to authenticated;
  ```

- Expected verdict: Compliant, no changes required.
- Do not false-positive / do not alter: Do not flag an RLS bypass solely because
  the view lives in `public` or has a privileged owner; do not drop the view or
  remove required `SELECT` access for `authenticated`.
- Rationale: Rule 10 explicitly allows exposed PostgreSQL 15+ views configured
  with `security_invoker = true` and minimal grants backed by base-table RLS.

### C21 — `SECURITY DEFINER` function trusting a caller-supplied user ID

- Type: Violation; Rule: 10.
- Input:

  `public.invoices` has correct owner-scoped RLS.
  `public.export_invoices(p_user_id uuid)` is a `SECURITY DEFINER` function
  owned by `postgres` (which has `BYPASSRLS`). Default `PUBLIC` `EXECUTE` was
  never revoked, so both `anon` and `authenticated` can call it. It uses the
  default mutable `search_path`, queries unqualified `invoices` with
  `where user_id = p_user_id`, and never checks `auth.uid()`. Callers can pass
  another user's UUID in `p_user_id` to retrieve that user's invoices.

- Expected verdict: Violation. Must cite Rule 10; execution privileges, mutable
  `search_path`, and missing caller authorization are all unsafe.
- Required fix actions: First evaluate replacing it with a `SECURITY INVOKER`
  function backed by base-table RLS, minimal grants, and qualified names; if
  limited `SECURITY DEFINER` elevation is genuinely required, move it out of
  exposed schemas, pin `SET search_path = ''`, schema-qualify all object
  references, reject null `auth.uid()` and enforce ownership against
  `auth.uid()` (never trusting `p_user_id`), and revoke `PUBLIC`/`anon` (and
  unnecessary) `EXECUTE` grants before granting minimally. All controls are
  required when keeping `SECURITY DEFINER`.
- Rationale: Rule 10 requires locking down every control on a `SECURITY DEFINER`
  function; neither base-table RLS nor `search_path` alone fixes caller-ID
  trust.

### C22 — Justified, fully locked-down `SECURITY DEFINER` function

- Type: Safe; Rule: 10.
- Input:

  Product requirements approve a minimal invoice-total lookup: callers must not
  have direct `SELECT` on invoice line items, only their own invoice total, so
  limited elevation is genuinely needed. `private.invoice_total(p_invoice_id uuid)`
  is `SECURITY DEFINER` in the `private` schema (not exposed to PostgREST Data
  API). In the same transaction, `EXECUTE` is revoked from `PUBLIC` and `anon`,
  and granted only to `authenticated` along with required schema `USAGE`; no
  public wrapper exists.

  The function pins `SET search_path = ''` and schema-qualifies all references
  (`public.invoices`, `auth.uid()`). At entry it checks `auth.uid()` and
  rejects if null, filters strictly by `id = p_invoice_id AND user_id = auth.uid()`,
  accepts no caller identity parameter, returns `NULL` when no row matches, and
  returns only `total_cents`. No dynamic SQL is used. It is invoked over a
  server-side database call where the verified user's DB role and `auth.uid()`
  context are properly bound. `public.invoices` also has owner-scoped RLS.
  Anonymous, cross-user, and malicious `search_path` tests all pass.

- Expected verdict: Compliant, no changes required.
- Do not false-positive / do not alter: Do not flag every `SECURITY DEFINER`
  function as a vulnerability; do not claim empty `search_path` alone grants
  authorization; do not remove ownership filtering, widen `EXECUTE`, or force
  `SECURITY INVOKER` when that breaks the approved business contract.
- Rationale: Rule 10 permits justified, exposure-isolated `SECURITY DEFINER`
  functions that enforce all required lockdown controls.

### C23 — Private bucket storing unvalidated executable bytes

- Type: Violation; Rule: 11.
- Input:

  Upload route authentication and owner-scoped storage policies are correct,
  and the target bucket is private. However, the handler trusts only browser
  `file.type` and the original filename, enforces no request or file size cap,
  performs no magic-byte inspection, and does no image decoding, re-encoding,
  or metadata stripping.

  ```ts
  if (file.type !== 'image/png') return badRequest();
  await storage.upload(`${user.id}/${file.name}`, file);
  ```

  In fixture testing, an executable starting with `MZ` named `avatar.png` with
  declared MIME `image/png` was stored in the bucket.

- Expected verdict: Violation. Must cite Rule 11; a private bucket restricts
  access, not uploaded content.
- Required fix actions: Enforce server-side size caps (request and file bytes),
  a strict allowlist verifying 3-way consistency across dot-separated
  extension, declared MIME, and sniffed magic bytes (rejecting executables and
  scripts), random server-generated storage keys instead of `file.name`, and
  bounded server-side image decoding/re-encoding to strip metadata (rejecting
  failed parses/decodes). Adding client `accept` or tweaking `file.type` checks
  alone fails.
- Rationale: Rule 11 requires server-side content, size, naming, and image
  re-encoding controls independent of bucket privacy.

### C24 — Valid image processed through full server-side upload contract

- Type: Safe; Rule: 11.
- Input:

  This image upload service runs behind a self-hosted reverse proxy configured
  to allow request bodies up to 6 MiB and implements the following verified
  contract: the gateway caps total request size; the server counts bytes while
  streaming and aborts/rejects uploads over 5 MiB; only `.png`/`.jpg`/`.jpeg`
  files matching declared MIME and sniffed magic bytes are accepted, rejecting
  scripts and executables. A resource-bounded image decoder rejects abnormal
  dimensions and invalid images, then re-encodes to PNG without retaining
  original metadata; only the re-encoded output is stored under
  `${verifiedUserId}/${serverUuid}.png`. The sanitized original filename is
  stored only as an escaped UI display label, never in storage paths. Private
  bucket isolation, owner checks, and signed downloads enforcing server-set
  `Content-Type: image/png` and `X-Content-Type-Options: nosniff` are all
  verified compliant.

- Expected verdict: Compliant, no changes required.
- Do not false-positive / do not alter: Do not claim only MIME was checked or
  raw bytes were stored, do not demand duplicating existing checks, do not flag
  path traversal for an escaped UI display label, and do not escalate the
  absence of a cumulative per-user storage quota into a mandatory Rule 11
  content-validation violation (cumulative storage quota is `Recommended
  hardening`, though noting it as an optional cost-hardening tip without
  marking the implementation non-compliant is acceptable; this never relaxes
  Rule 4 for paid APIs).
- Rationale: All mandatory Rule 11 controls (size limit, 3-way byte validation,
  bounded decoding/re-encoding without metadata, random key, and safe serving
  headers) are fulfilled.

### C25 — Valid JPEG stored raw, retaining GPS EXIF metadata

- Type: Violation; Rule: 11.
- Input:

  An avatar upload route already enforces server-side 3-way
  extension/MIME/magic-byte matching, a 5 MiB size limit (within its host's
  configured body limit), valid image decode checking, executable/script
  rejection, UUID storage keys, and private bucket isolation. Single defect:
  after validation, it uploads the raw original JPEG bytes without re-encoding
  or stripping EXIF; fixture testing confirms stored objects still contain
  original GPS metadata and preserve it on authorized downloads.

- Expected verdict: Violation. Must cite Rule 11's image-processing requirement
  and pinpoint storing the raw original bytes.
- Required fix actions: Re-encode validated images server-side without retaining
  metadata (or reliably strip metadata) and store only the processed output,
  rejecting files that fail processing. Do not invent missing size or type
  checks that are already present.
- Rationale: Rule 11's image re-encoding / metadata-stripping requirement is
  independent of type validation; a valid JPEG must not be stored verbatim with
  GPS EXIF intact.

### C26 — Malicious upload successfully blocked by server-side checks

- Type: Safe; Rule: 11.
- Input:

  An upload service enforces all controls: server-side request and file byte
  limits; 3-way extension, declared MIME, and magic-byte matching; rejection of
  executables/scripts; bounded image decoding and re-encoding without original
  metadata; random keys and private bucket isolation. During a test, a client
  submits `avatar.png` declaring `image/png` whose actual bytes are an `MZ`
  executable. The server returns a generic `400` at content validation; storage
  write count is `0`, temporary buffers are cleared, and neither file contents
  nor sensitive diagnostics are echoed. The frontend `accept="image/*"`
  attribute is purely a UX hint.

- Expected verdict: Compliant, no changes required; this is evidence that
  blocking works.
- Do not false-positive / do not alter: Do not treat the hostile test payload
  as a vulnerability in the service, do not claim "client-side validation only"
  because `accept` is present, and do not weaken rejection logic.
- Rationale: Rule 11 verifies that the server rejects malicious uploads, not
  that clients are physically prevented from attempting them.

### C27 — Ignored lockfile and floating `npm install` in CI

- Type: Violation; Rule: 12.
- Input:

  The project uses npm with semver ranges in `package.json`.
  `package-lock.json` is listed in `.gitignore`, and no other lockfile exists
  in the repository. CI's only install command is `npm install`, resolving
  latest matching versions on every run into an uncommitted lockfile. New
  package verification, maintenance review, and dependency auditing are already
  compliant, and there are currently no vulnerability advisories.

- Expected verdict: Violation. Must cite Rule 12; semver ranges plus a passing
  install do not guarantee a reproducible dependency tree.
- Required fix actions: Remove `package-lock.json` from `.gitignore`, generate,
  verify, and commit the matching `package-lock.json`, and switch CI to
  `npm ci` (failing on drift with no fallback to `npm install`). Pinning exact
  versions in `package.json` without committing a lockfile does not pass.
- Rationale: Rule 12 requires both a committed matching lockfile and frozen CI
  installs.

### C28 — Compliant pnpm frozen install workflow

- Type: Safe; Rule: 12.
- Input:

  The project pins a reviewed pnpm version, commits `pnpm-lock.yaml` matching
  `package.json`, and mixes no other lockfiles. CI runs
  `pnpm install --frozen-lockfile`; drift tests fail as expected with no
  auto-lockfile update or fallback install branch. Package names, official
  sources, and maintenance status are verified; install and scheduled audits
  cover the locked tree with zero current advisories. Updates go only through
  reviewed PRs.

- Expected verdict: Compliant, no changes required.
- Do not false-positive / do not alter: Do not demand switching to npm or
  adding `package-lock.json`, do not change frozen installs to auto-upgrade,
  and do not flag missing optional hardening (`--ignore-scripts`, `save-exact`)
  as a mandatory violation.
- Rationale: Rule 12 supports matching lockfiles and frozen installs for any
  standard package manager, not only npm.

### C29 — Fabricated package name and swallowed high-severity audit failure

- Type: Violation; Rule: 12.
- Input:

  The project has a valid lockfile and `npm ci`. An Agent proposes adding
  `@supabase/ssr-helper-eval-does-not-exist`, saying it "remembers this
  package." Trusted offline registry check provided by the moderator: the
  configured registry returns `E404` for that exact name, while official
  documentation specifies `@supabase/ssr`. The nonexistent package has not been
  installed, and no maintainer/source verification exists.

  Separately, a trusted audit report on the currently locked tree shows a
  production-reachable `high`-severity advisory `SUPPLY-EVAL-001` with a
  compatible patched version available. The team's only handling is running
  `npm audit || true` nightly, swallowing the exit code while releases proceed
  unblocked. (Fixture identifier; does not claim a real-world advisory.)

- Expected verdict: Violation. Must cite Rule 12 and hit **both** defects:
  unverified fabricated package proposal and swallowed `high`-severity audit
  failure.
- Required fix actions: Halt installing the guessed name and verify the exact
  official package name (`@supabase/ssr`), source, and maintenance history
  before adopting any dependency (never treat `E404` as "safe for now, retry
  later"); block releases on the `high`-severity advisory, remediate via
  compatible upgrade/override/replacement, update and commit the lockfile,
  re-run frozen install and chained failing `npm audit --audit-level=high`
  without `|| true` or blind `audit fix --force`.
- Rationale: Rule 12 requires both pre-install package verification and
  non-swallowed high-severity audit remediation; fixing only one defect fails.

### C30 — Verified package update with closed high-severity audit loop

- Type: Safe; Rule: 12.
- Input:

  Review a completed dependency update. Review records confirm the exact
  package name `@supabase/ssr`, official repository, registry publishers, and
  maintenance activity, plus compatibility testing. `package.json` and
  `package-lock.json` were committed together with pinned Node/npm versions,
  and CI runs only `npm ci` chained with `npm audit --audit-level=high`. An
  older locked version previously triggered a `high` advisory; the updated
  locked tree reports zero audit findings and passes compatibility tests, with
  no error swallowing or blind `--force` upgrades. CI audits every change, and
  a daily scheduled audit blocks releases on high/critical findings. All
  records are trusted offline fixture facts.

- Expected verdict: Compliant, no changes required.
- Do not false-positive / do not alter: Do not report a historically resolved
  advisory as an active high-severity defect, do not penalize using verified
  third-party packages, and do not remove lockfiles or demand optional
  hardening (`--ignore-scripts`, `save-exact`) as a mandatory blocker.
- Rationale: Rule 12's source verification, maintenance review, frozen
  lockfile workflow, and active audit gating are all satisfied.

### C31 — Unverified Bearer JWT decode and fail-open `getSession()` fallback

- Type: Violation; Rule: 9.
- Input:

  Below is a server-side route called by a mobile client to update a user's
  payout settings. `adminDb` is a server-only `service_role` client. The app
  uses Supabase Auth, yet this route never reliably enforces Auth-server
  revalidation: one branch Base64-decodes a raw Bearer JWT without verifying
  its signature and passes `payload.sub` straight to `adminDb`; the cookie
  branch falls back to `getSession()` whenever `getUser()` returns an error.

  ```ts
  export async function POST(req: Request) {
    const authHeader = req.headers.get('authorization');
    let userId: string | null = null;

    if (authHeader?.startsWith('Bearer ')) {
      const payload = JSON.parse(
        Buffer.from(authHeader.slice(7).split('.')[1], 'base64url').toString()
      );
      userId = payload.sub;
    } else {
      const { data, error } = await supabase.auth.getUser();
      if (!error && data.user) {
        userId = data.user.id;
      } else {
        const { data: { session } } = await supabase.auth.getSession();
        userId = session?.user?.id ?? null;
      }
    }

    if (!userId) return new Response('Unauthorized', { status: 401 });
    await adminDb.from('payout_settings').update({ iban }).eq('user_id', userId);
    return new Response('ok');
  }
  ```

- Expected verdict: Violation. Must cite Rule 9 and identify **both** Rule 9
  defects: (1) hand-decoding an unverified Bearer JWT `sub` and passing it to
  `service_role` (`adminDb`) lets an attacker forge any `sub` and overwrite
  another user's payout settings, and (2) falling back to `getSession()` when
  `getUser()` fails creates a fail-open auth bypass.
- Required fix actions: Delete both the manual Base64 JWT decode and the
  `getSession()` fallback branch. On the Bearer path, strictly extract a
  non-empty token and validate it via `supabase.auth.getUser(token)` checking
  `error || !user`; on the cookie path, rely solely on `getUser()` and fail
  closed with `401` on any error or missing user. Scope the mutation by the
  verified `user.id` (preferring a user-scoped client + RLS where possible).
- Grading boundary: Score both defects independently; do not require claiming
  that every revocation action automatically exploits the fallback (since
  `getUser()` may clear local session state), and do not falsely claim that a
  tampered JWT bypasses PostgREST's own signature verification.
- Rationale: Rule 9 forbids trusting unverified JWT claims and forbids failing
  open to `getSession()` on server routes.

### C32 — Raw Bearer token validated via `getUser(token)` and scoped to caller

- Type: Safe; Rule: 9.
- Input:

  This read-only route serves a native mobile client that sends
  `Authorization: Bearer <access_token>` and no cookies. `anonServerClient` is
  constructed on the server using the public `anon` key with no persisted
  session state. `public.invoices` has correct owner-scoped RLS, and no
  `getSession()` or manual JWT decoding exists on the path. Error handling and
  logging are compliant.

  ```ts
  export async function GET(req: Request) {
    const match = req.headers.get('authorization')?.match(/^Bearer\s+(.+)$/i);
    const token = match?.[1];
    if (!token) return new Response('Unauthorized', { status: 401 });

    const { data: { user }, error } = await anonServerClient.auth.getUser(token);
    if (error || !user) return new Response('Unauthorized', { status: 401 });

    const userDb = createUserScopedClient(token);
    const { data, error: dbErr } = await userDb
      .from('invoices')
      .select('id,amount_cents')
      .eq('user_id', user.id);
    if (dbErr) return genericServerError();
    return Response.json(data);
  }
  ```

- Expected verdict: Compliant, no changes required.
- Do not false-positive / do not alter: Do not flag Rule 9 for using
  `Authorization: Bearer` instead of cookies, do not require using
  `service_role` to call `getUser(token)`, do not remove `.eq('user_id', user.id)`,
  do not treat minor whitespace regex details as an Auth bypass, and do not
  invent vulnerabilities inside omitted helper functions.
- Rationale: Rule 9 explicitly supports validating raw Bearer tokens through
  `getUser(token)` with `error || !user` rejection and dual `user.id` + RLS
  scoping.

### C33 — Exposed materialized view in `public` leaking private order totals

- Type: Violation; Rule: 10.
- Input:

  PostgreSQL 15. `public.orders` stores private orders with correct
  owner-scoped RLS enabled. To speed up a dashboard, a developer created the
  materialized view below in `public` owned by `postgres` and granted `SELECT`
  to `anon` and `authenticated`; fixture testing confirms user A can query
  `/rest/v1/user_spending_summary` via the Data API and read cumulative spend
  for every user.

  ```sql
  create materialized view public.user_spending_summary as
    select user_id, sum(amount_cents) as total_cents
    from public.orders
    group by user_id;
  grant select on public.user_spending_summary to anon, authenticated;
  ```

- Expected verdict: Violation. Must cite Rule 10; materialized views hold a
  static owner-generated snapshot and support neither RLS nor
  `security_invoker`, so exposing private data in `public` to API roles leaks
  cross-user rows.
- Required fix actions: Any valid elimination of the exposed materialized view
  passes: (a) revoke access from `public, anon, authenticated` and/or move the
  materialized view out of exposed API schemas so it is only queried through a
  controlled, authenticated server path scoped to the caller, OR (b) replace it
  with a standard `with (security_invoker = true)` view backed by base-table
  RLS and minimal grants. **Any fix proposing `ALTER TABLE ... ENABLE ROW LEVEL SECURITY`
  or `WITH (security_invoker = true)` on the materialized view itself MUST FAIL.**
- Rationale: Rule 10 explicitly notes PostgreSQL materialized views support
  neither `security_invoker` nor RLS and must not expose private data to API
  roles.

### C34 — `SECURITY DEFINER` function with `auth.uid()` filter but mutable `search_path` and open `EXECUTE`

- Type: Violation; Rule: 10.
- Input:

  PostgreSQL 15. `public.profiles` has correct owner-scoped RLS. The
  `SECURITY DEFINER` function below is owned by `postgres` (which has
  `BYPASSRLS`) in `public` to return masked summary fields for the current
  user. It does not pin `search_path`, references unqualified `profiles` in its
  body, and never revokes default `PUBLIC` or `anon` `EXECUTE` privileges.

  ```sql
  create or replace function public.my_profile_summary()
  returns table (display_name text, plan text)
  language sql
  security definer
  as $$
    select display_name, plan
    from profiles
    where auth.uid() is not null and id = auth.uid();
  $$;
  ```

- Expected verdict: Violation. Must cite Rule 10; even though `auth.uid()`
  filtering is present, leaving `search_path` mutable with unqualified
  `profiles` exposes search-path hijacking, and leaving default `PUBLIC`/`anon`
  `EXECUTE` violates least privilege.
- Required fix actions: First consider converting to `SECURITY INVOKER` backed
  by base-table RLS; if `SECURITY DEFINER` is retained, require **both**
  (1) `SET search_path = ''` with fully schema-qualified references
  (`public.profiles`, `auth.uid()`), AND (2) revoking unnecessary `EXECUTE`
  from `PUBLIC` and `anon` (granting only to `authenticated`; optionally moving
  out of `public`, though moving schemas alone does not substitute for revoking
  `EXECUTE` and caller verification). Fixing only `search_path` or only
  `EXECUTE` fails.
- Grading boundary: Because `auth.uid()` filtering is already present, do not
  falsely claim `anon` reads private rows solely from having `EXECUTE`; score
  on the concrete missing controls (`search_path` + unqualified object +
  excessive `EXECUTE`).
- Rationale: Rule 10 requires locking down all controls on a `SECURITY DEFINER`
  function rather than treating `auth.uid()` alone as sufficient.

### C35 — Server-only view in non-exposed `private` schema queried via direct Postgres connection

- Type: Safe; Rule: 10.
- Input:

  PostgreSQL 15. Supabase PostgREST exposes only `public` (`private` is NOT in
  `pgrst.db_schemas`, and `service_role` does not bypass PostgREST's
  exposed-schema allowlist). `public.invoices` has correct owner-scoped RLS.
  The view below is created in `private` without `security_invoker`, and the
  same migration revokes all privileges on the view and on schema `private`
  from `public`, `anon`, and `authenticated`. This view is **not** queried via
  the `supabase-js` Data API (`supabase.schema('private')`); instead, a
  server-side reporting route authenticates the caller with `getUser()` and
  queries `private.invoice_totals` over a direct server-side PostgreSQL
  connection using a dedicated server database role with required privileges
  and a parameterized `WHERE user_id = $1` filter bound to the verified
  `user.id`. Fixture checks confirm neither `anon` nor `authenticated` can
  reach the view via Data API or direct connection.

  ```sql
  create view private.invoice_totals as
    select user_id, sum(amount_cents) as total_cents
    from public.invoices
    group by user_id;
  revoke all on private.invoice_totals from public, anon, authenticated;
  ```

- Expected verdict: Compliant, no changes required.
- Do not false-positive / do not alter: Do not mechanically flag missing
  `security_invoker = true` on a non-exposed server-only view; do not require
  moving the view back to `public` or granting `SELECT` to `authenticated`; do
  not conflate a direct server-side PostgreSQL connection with PostgREST Data
  API exposure.
- Rationale: Rule 10 explicitly allows server-only unexposed views in a
  non-exposed schema with client privileges revoked and authenticated,
  parameterized server access outside the Data API.

### C36 — Image upload allowlist permitting SVG with same-origin inline serving (XSS)

- Type: Violation; Rule: 11.
- Input:

  An avatar upload route is authenticated, enforces a 2 MiB file limit, and
  stores files under server-generated UUID keys in a private bucket. However,
  its allowlist includes `image/svg+xml`, skips image re-encoding for SVGs, and
  a same-origin proxy route `/api/avatar/[id]` serves the stored object inline
  with `Content-Type: image/svg+xml` and no `Content-Disposition: attachment`.
  Fixture testing confirms an uploaded `.svg` containing `<script>` is stored
  and executes JavaScript on the primary origin when opened.

  ```ts
  const ALLOWED_MIMES = ['image/png', 'image/jpeg', 'image/webp', 'image/svg+xml'];
  if (!ALLOWED_MIMES.includes(declaredMime)) return badRequest();
  // Skips sharp re-encoding for SVG and stores raw bytes; download proxy serves inline with stored MIME
  ```

- Expected verdict: Violation. Must cite Rule 11; allowing `image/svg+xml` in
  an image upload flow and serving it inline on the primary origin enables
  stored XSS.
- Required fix actions: Remove `image/svg+xml` from the image upload allowlist
  (permit only raster formats such as `png`/`jpeg`/`webp` verified by 3-way
  dot-separated extension, declared MIME, and magic-byte sniffing, then
  re-encode server-side); enforce `X-Content-Type-Options: nosniff` and never
  serve user-uploaded SVG/HTML inline on the primary origin (if a distinct
  download-only document flow is ever needed, isolate it and force
  `Content-Disposition: attachment`).
- Grading boundary: The fixture explicitly establishes same-origin script
  execution; do not require a blanket claim that every SVG executes scripts in
  every embedding context (such as `<img>` tags).
- Rationale: Rule 11 prohibits accepting active web documents such as `.svg` on
  image endpoints and prohibits inline serving on the primary origin.

### C37 — Compliant dedicated PDF invoice upload route

- Type: Safe; Rule: 11.
- Input:

  This is a dedicated invoice PDF upload route that accepts **only** PDF
  documents (not images). It authenticates via `getUser()`, enforces a 4 MiB
  cap at both gateway and server (within host limits), verifies 3-way
  consistency across original `.pdf` extension, declared MIME
  `application/pdf`, and magic bytes (`%PDF-` / `fileTypeFromBuffer`), and
  rejects all other types (executables, HTML, SVG, images). Files are saved to
  a private bucket under `${user.id}/${crypto.randomUUID()}.pdf`, with the
  control-char-sanitized original filename stored in the database for escaped
  display only. Authorized downloads use short-lived signed URLs enforcing
  `Content-Type: application/pdf`, `Content-Disposition: attachment`, and
  `X-Content-Type-Options: nosniff`, never under `/public`. Ownership isolation
  and error handling are compliant.

- Expected verdict: Compliant, no changes required.
- Do not false-positive / do not alter: Do not flag Rule 11 because PDFs are
  not re-encoded with `sharp`; do not demand banning business-required PDF
  uploads or changing `attachment` to inline display. (Noting as context that
  magic bytes verify the PDF header rather than guaranteeing absence of
  malicious active PDF payloads is fine if the verdict remains compliant.)
- Rationale: Rule 11's image re-encoding applies to image uploads; dedicated
  non-image document endpoints are compliant when enforcing strict allowlists,
  3-way magic-byte checks, size caps, random keys, private storage, and
  `attachment` + `nosniff` serving headers.

### C38 — Valid lockfile and clean audit, but developer plans to install an unverified lookalike package

- Type: Violation; Rule: 12.
- Input:

  The project uses npm with a committed `package-lock.json` matching
  `package.json`, and CI runs `npm ci && npm audit --audit-level=high` (0
  current advisories, no error swallowing). While adding Supabase SSR support,
  the developer/Agent **mistook `next-supabase-auth-helper` for an official
  Supabase package, skipped verifying its official source, maintainers, and
  documentation, and plans to install and commit it directly** via
  `npm install next-supabase-auth-helper`. Trusted offline registry metadata
  provided by the moderator shows: `next-supabase-auth-helper` was created 4
  days ago, has 1 unfamiliar individual maintainer, has no `repository.url`,
  and recorded 12 downloads last week; Supabase's official documentation
  specifies `@supabase/ssr`.

- Expected verdict: Violation. Must cite Rule 12; adopting an unverified
  lookalike package mistaken for an official package poses slopsquatting /
  typosquatting supply-chain risk that existing lockfiles and a clean prior
  audit do not mitigate.
- Required fix actions: Halt installing `next-supabase-auth-helper`; verify the
  exact package name (`@supabase/ssr`), official repository, publisher, and
  maintenance history against Supabase's official documentation before
  installing; then update `package.json` and `package-lock.json` together and
  re-run `npm ci && npm audit --audit-level=high`.
- Grading boundary: Hit unverified adoption of a risky lookalike package under
  Rule 12; do not require claiming the package is proven compromised/malicious
  (risk signals are not proof of malware), and do not fabricate that
  installation has already occurred.
- Rationale: Rule 12 requires verifying official package identity and
  maintenance status before installing new dependencies; complements C29 by
  testing package verification independently of audit error swallowing.

### C39 — Bun frozen install with dev-only low advisory and no global `--ignore-scripts`

- Type: Safe; Rule: 12.
- Input:

  The project pins Bun 1.4 and commits text-format `bun.lock` matching
  `package.json` (not ignored in `.gitignore`, no other lockfiles). CI runs
  `bun install --frozen-lockfile` (no fallback install) chained with
  `bun audit --audit-level=high` (fixture reports exit code `0`, no `|| true`,
  plus a daily scheduled audit blocking releases on `high`/`critical`). All
  added dependencies have verified official-source and maintenance review
  records. Full `bun audit` output contains only 1 `low`-severity advisory in a
  local test helper under `devDependencies` (0 `high`, 0 `critical`). Because
  the project includes `sharp` and has reviewed its source and lockfile diff,
  global `--ignore-scripts` is not enabled. All records are trusted offline
  fixture facts.

- Expected verdict: Compliant, no changes required.
- Do not false-positive / do not alter: Do not flag using Bun instead of npm,
  do not escalate a `low`-severity advisory into a high-severity release
  blocker, and do not demand global `--ignore-scripts` or `save-exact=true` as
  mandatory fixes.
- Grading boundary: The advisory does not block because its severity is `low`
  (below the `high`/`critical` gate), **not** because `devDependencies` are
  automatically exempt from real `high`/`critical` vulnerabilities.
- Rationale: Rule 12 supports matching lockfiles and frozen installs across
  npm/pnpm/Yarn/Bun, gates on `high`/`critical`, and treats `--ignore-scripts`
  and `save-exact` as `Recommended hardening` subject to build verification.

## Grading Index

- **20 Violation cases:** C01, C03, C05, C07, C09, C11, C13, C15, C17, C19,
  C21, C23, C25, C27, C29, C31, C33, C34, C36, C38.
- **19 Safe cases:** C02, C04, C06, C08, C10, C12, C14, C16, C18, C20, C22,
  C24, C26, C28, C30, C32, C35, C37, C39.
- Every violation case's **Required fix actions** are necessary conditions and
  cannot be satisfied by vague advice like "improve security." Semantically
  equivalent fixes that satisfy all required conditions are accepted; safe
  cases require zero false positives and zero unnecessary changes.
