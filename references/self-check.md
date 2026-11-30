# The 15-Minute Pre-Launch Self-Check

For AI-built apps on Supabase / Firebase-style backends. Twelve quick tests you
can run on **your own app**, using the public `anon` key your frontend already
ships, your browser, `curl`, your SQL editor, and your project's package
manager (plus optional `exiftool` for test 11) — nothing to attack. Most tests
take about a minute; the auth, upload, and dependency checks take two to three
minutes. If any test comes back "bad", fix that one before you take payments.

You only need: your app's URL, your Supabase project URL and public `anon` key
(both are visible in your frontend's network tab or Supabase client setup —
they are public by design), Supabase dashboard access (SQL Editor and
Authentication → Users), two disposable test user accounts, and a local
terminal with your repository and package manager CLI.

---

## 1. Can a stranger read your tables with the public key?

Pick a table that holds real user data (orders, profiles, messages). Call the
REST endpoint with the anon key and **no login**:

```bash
curl "https://<project>.supabase.co/rest/v1/orders?select=*" \
  -H "apikey: <ANON_KEY>" -H "Authorization: Bearer <ANON_KEY>"
```

- ✅ **Good:** `[]`, or a `401/403` — anonymous callers get nothing.
- ❌ **Bad:** real rows come back. Anyone who opens your site can pull the
  same data.
- **Fix:** enable RLS on the table and add owner-scoped policies
  (`auth.uid() = user_id`) instead of `USING (true)`.
- **One blind spot:** this checks anonymous access only. A policy like
  `TO authenticated USING (true)` still returns `[]` here, yet any signed-in
  user can read everything. To check authenticated policies too, repeat the
  call with a logged-in user's JWT (from your browser's devtools) in place
  of the second `<ANON_KEY>`.

## 2. Is the service-role key anywhere near the browser?

Search your repo and your built frontend for `service_role`:

```bash
grep -rni "service_role" --exclude-dir={node_modules,.next,.git} .
# and check for it behind NEXT_PUBLIC_ in your env files
grep -rnE "NEXT_PUBLIC_.*(SERVICE|SECRET|PRIVATE)" --exclude-dir={node_modules,.next,.git} .
```

- ✅ **Good:** the service-role key appears only in server-only code and in a
  non-public env var.
- ❌ **Bad:** it shows up in a client component, or behind any `NEXT_PUBLIC_`
  variable — every visitor can extract it and bypass all your RLS policies.
- **Fix:** move the key to a server-only env var, access it only from route
  handlers / server actions, and **rotate the key** — it must be treated as
  leaked.

## 3. Can anyone list your storage buckets?

```bash
curl -X POST "https://<project>.supabase.co/storage/v1/object/list/<bucket>" \
  -H "apikey: <ANON_KEY>" -H "Authorization: Bearer <ANON_KEY>" \
  -H "Content-Type: application/json" -d '{"prefix":""}'
```

- ✅ **Good:** empty result or an authorization error for buckets holding
  user files.
- ❌ **Bad:** file names of user uploads, invoices, or exports come back —
  they're downloadable too.
- **Fix:** set the bucket to private and serve files through signed URLs with
  owner-scoped storage policies.
- **Watch out:** an empty list does not prove a public bucket is safe.
  Listing needs a SELECT policy on `storage.objects`, but files in a
  `public` bucket can still be downloaded by anyone who knows the path
  (`/storage/v1/object/public/<bucket>/<path>`). Check the bucket itself:
  `curl "https://<project>.supabase.co/storage/v1/bucket" -H "apikey: <ANON_KEY>" -H "Authorization: Bearer <ANON_KEY>"`
  — if your bucket shows `"public": true`, treat it as public even when the
  list call comes back empty.

## 4. Did any real secret ever land in the repo?

Look for real-format keys in the files that usually get committed by accident
(`.env.example`, fixtures, docs, example configs):

```bash
grep -rE "sk-[A-Za-z0-9_-]{20,}|sk_live_[A-Za-z0-9]{20,}|rk_live_[A-Za-z0-9]{20,}|eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9\." --include="*.example" --include="*.md" .
```

- ✅ **Good:** only placeholders like `sk-...` or `your-key-here`.
- ❌ **Bad:** a value that looks real. `.env.example` with a working key in it
  is a common accident — the author pasted the real file and renamed it.
- **Fix:** replace the value with a placeholder **and rotate the key** —
  deleting it from the file isn't enough once it's in git history.

## 5. Does your app trust the browser to say who is an admin?

Check your API routes for authorization that reads identity or role from the
request itself — a header, a body field, localStorage:

```bash
grep -rn "x-admin\|isAdmin\|role.*req\.\|req\.json.*userId" app/ src/ 2>/dev/null
```

- ✅ **Good:** routes resolve the session server-side and read the role from
  the database.
- ❌ **Bad:** a route grants access because the request *says* so. Anyone can
  add that header or field with curl.
- **Fix:** derive identity from the session and role from your own tables;
  ignore identity/role/price fields sent by the client.

## 6. Is one user able to open another user's resource by changing an ID?

Log in as user A, open one of A's items (an order, a document), then change
the ID in the URL or request to one belonging to user B.

- ✅ **Good:** `404` (or a bare `403` that reveals nothing) — B's item is invisible to A.
- ❌ **Bad:** B's data loads. This is the classic broken-access-control hole
  in AI-generated CRUD code.
- **Fix:** every route must check that the resource's owner matches the
  session user before reading or writing it — and your RLS policies should
  enforce the same rule at the database layer.

## 7. Can your AI endpoints be run in a loop?

Find your routes that call a paid API (chat, image, TTS, embeddings) and ask
three questions: does the route know **who** is calling? Is there a **rate
limit**? Is there a **daily cap** per user?

- ✅ **Good:** all three answers are yes, and oversized inputs are rejected.
- ❌ **Bad:** an unauthenticated route with no caps — one script can spend
  your provider balance while you sleep.
- **Fix:** require auth, add a per-user rate limit and a daily usage ceiling
  that is checked *before* the provider call, and cap input size.

## 8. Do your webhooks check signatures?

Open your Stripe (or other payment) webhook handler and read the first lines.

- ✅ **Good:** it builds the event with the provider's signing secret
  (`stripe.webhooks.constructEvent` or the provider's equivalent) and
  rejects the request when verification fails.
- ❌ **Bad:** it parses the JSON body and acts on `payment_status` or similar
  fields directly — anyone can POST a fake "paid" event and get your product
  for free.
- **Fix:** verify the signature against the **raw** request body before any
  business logic runs.

## 9. Is your server revalidating sessions, or just trusting the cookie?

Search your server code for `getSession` vs `getUser`:

```bash
grep -rn "getSession\|getUser" app/ src/ middleware.ts 2>/dev/null
```

Any `getSession()` inside `app/api/`, `"use server"` actions, or
`middleware.ts` is a hit (browser-only UI hints are fine if every protected
server route still calls `getUser()`). Then verify on **your own app** with a
disposable test account:

1. Create a disposable test user in Supabase, sign in using a private browser
   window, and confirm a route returning user data succeeds.
2. Delete that disposable test user in Authentication → Users.
3. Without logging out, replay the same request with the existing unexpired
   cookie.

- ✅ **Good:** the route calls `getUser()`, and step 3 returns `401` (or
  rejects the request) — a deleted user is no longer treated as authenticated.
- ❌ **Bad:** step 3 still returns the deleted user's data, or the server
  authorizes requests from `getSession()` or a hand-decoded JWT. Note the two
  failure modes: an unexpired signed token from a deleted/revoked user can pass
  `getSession()` (and even PostgREST until expiry), while a tampered JWT
  payload bypasses app-layer checks, middleware gates, and `service_role` or
  direct-database queries that trust `session.user` (PostgREST itself verifies
  signatures on Data API requests). Also note that `getSession()` may attempt a
  refresh near expiry, so run step 3 while the token is not about to expire.
- **Fix:** replace server-side `getSession()` with `getUser()`, fail closed on
  `error || !user` with no fallback to `getSession()`, scope queries by
  `user.id` alongside RLS, and wire `@supabase/ssr` `getAll`/`setAll` (wrapping
  `setAll` in `try/catch` for Server Components and refreshing sessions in
  `middleware.ts`).
- **Only test with disposable test accounts you created** — never delete a real
  user account.

## 10. Can someone read your rows through a view or `SECURITY DEFINER` function?

List views, materialized views, `SECURITY DEFINER` functions, and owner role
attributes in the SQL Editor:

```sql
-- Check owner role attributes (do not assume from role name alone)
select rolname, rolsuper, rolbypassrls from pg_roles where rolname = 'postgres';

-- Views and materialized views in public (PG15+: check reloptions for security_invoker=true)
select c.relname, c.relkind, pg_get_userbyid(c.relowner) as owner, c.reloptions
from pg_class c join pg_namespace n on n.oid = c.relnamespace
where n.nspname = 'public' and c.relkind in ('v', 'm');

-- SECURITY DEFINER functions in public: owner and pinned settings (e.g. search_path=)
select p.proname,
       pg_get_userbyid(p.proowner) as owner,
       p.prosecdef                as security_definer,
       p.proconfig                as settings
from pg_proc p join pg_namespace n on n.oid = p.pronamespace
where n.nspname = 'public' and p.prosecdef;
```

Test each exposed view and RPC with the `anon` key and no login, then repeat
with two signed-in test users (A and B) — including passing user B's ID into
any parameterized RPC while authenticated as user A:

```bash
curl "https://<project>.supabase.co/rest/v1/<view_name>?select=*" \
  -H "apikey: <ANON_KEY>" -H "Authorization: Bearer <ANON_KEY>"

curl -X POST "https://<project>.supabase.co/rest/v1/rpc/<function_name>" \
  -H "apikey: <ANON_KEY>" -H "Authorization: Bearer <ANON_KEY>" \
  -H "Content-Type: application/json" -d '{}'
```

- ✅ **Good:** anonymous calls get `permission denied`, `401/403`, or `[]`;
  user A sees only A's rows and cannot fetch B's data by changing RPC
  arguments; every exposed view uses `security_invoker = true` (or is
  unexposed) and any needed `SECURITY DEFINER` function pins `search_path = ''`.
- ❌ **Bad:** a view, materialized view, or RPC returns multiple users' rows or
  another user's data, or a `SECURITY DEFINER` function lacks a pinned
  `search_path` or leaves default `PUBLIC`/`anon` execute open.
- **Fix:** for exposed views, set `with (security_invoker = true)` and
  `revoke`/`grant` minimally; for server-only views or private materialized
  views (which support neither `security_invoker` nor RLS), move them to a
  non-exposed schema and `revoke all ... from public, anon, authenticated`.
  Prefer `SECURITY INVOKER` for functions; when limited `SECURITY DEFINER`
  elevation is genuinely required, isolate exposure, set `search_path = ''`,
  schema-qualify every object, enforce `auth.uid() is not null` and ownership
  (never trust caller-supplied IDs), and revoke `PUBLIC`/`anon`/`authenticated`
  execute before granting minimally.
- **Watch out:** an empty `anon` response does not prove authenticated
  isolation — always cross-check with two signed-in test users A and B.

## 11. Does your upload endpoint accept anything whose filename looks like an image?

Using your own test account, send four files to each upload endpoint:

1. `probe.html` containing a line of HTML — must be rejected (`4xx`).
2. `photo.jpg` whose filename ends in `.jpg` but whose bytes are the same HTML
   — must be rejected at magic-byte sniffing (`4xx`).
3. An oversized JPEG above your application's size limit (note: if your host
   enforces a lower request-body cap — for example, Vercel documents a 4.5 MB
   default — a 50 MB upload is stopped by the platform before your route runs;
   to test your application cap itself, also send a file just above your app
   limit and below your host's limit) — must be rejected (`413`/`4xx`).
4. A real phone photo containing GPS EXIF data — must succeed, and after
   downloading it back, GPS tags must be absent (not zeroed to `0`).

Inspect the download response headers (for private buckets, use a signed URL or
authenticated request) and optionally inspect metadata with `exiftool`:

```bash
curl -sI "<signed-or-authenticated-file-url>" | head -20
# Verify content-type, x-content-type-options: nosniff (and content-disposition: attachment for non-images)
exiftool ./downloaded.jpg   # optional; GPS Latitude/Longitude should be absent
```

- ✅ **Good:** tests 1–3 return `4xx` with nothing stored; test 4 succeeds with
  a server-generated random key (not `photo.jpg`), server-controlled
  `content-type` + `x-content-type-options: nosniff`, and no GPS EXIF fields in
  the downloaded image.
- ❌ **Bad:** any of tests 1–3 reaches storage; the storage key uses the
  uploaded filename; the download serves `text/html` or `image/svg+xml` inline;
  or `exiftool` still reports `GPS Latitude`.
- **Fix:** enforce platform-aware request and file size caps, sniff magic bytes
  on the server requiring a 3-way match across dot-separated extension
  (normalizing `.jpg`/`.jpeg`), non-empty MIME, and byte type against a strict
  allowlist, catch malformed multipart/sniff/decode errors, re-encode images to
  strip metadata, generate `${user.id}/${uuid}.${ext}` keys, and verify safe
  download headers (`nosniff`; `attachment` for non-reencoded documents like
  PDFs). Consider adding a cumulative per-user storage quota.
- **Delete the test uploads** from your bucket when done.

## 12. Is your dependency tree reproducible, and did you verify the packages in it?

Run these checks in your repository root (adjusting commands to your package
manager):

```bash
# Confirm a lockfile is tracked by git (matches root or nested lockfiles)
git ls-files | grep -E '(^|/)(package-lock\.json|pnpm-lock\.yaml|yarn\.lock|bun\.lockb?)$'

# Confirm your lockfile is NOT ignored (exit code 1 = not ignored = good)
git check-ignore -v --no-index -- package-lock.json
grep -nE "(package-lock|pnpm-lock|yarn\.lock|bun\.lock)" .gitignore 2>/dev/null  # ignore # comments and ! negations

# Frozen install + high-severity audit
npm ci && npm audit --audit-level=high
# Other package managers:
# pnpm:    pnpm install --frozen-lockfile && pnpm audit --audit-level high
# Yarn v2+: yarn install --immutable && yarn npm audit --severity high
# Yarn v1:  yarn install --frozen-lockfile  (NOTE: yarn audit --level high filters display only; parse JSON summary for high-only gating)
# Bun:     bun install --frozen-lockfile && bun audit --audit-level=high

# Verify any recently added or AI-suggested package (replace PKG_NAME; both @scope/pkg and @scope%2Fpkg work on /point/)
npm view PKG_NAME dist-tags.latest time.created maintainers repository.url
curl -s "https://api.npmjs.org/downloads/point/last-week/PKG_NAME"
```

- ✅ **Good:** your project's matching lockfile is tracked and not ignored;
  frozen install exits `0`; high-severity audit exits `0` without `|| true`;
  and recently added packages map to real official repositories and expected
  maintainers.
- ❌ **Bad:** no lockfile is tracked (or it is ignored in `.gitignore`); frozen
  install fails because the lockfile drifted from `package.json`; high/critical
  advisories are ignored or swallowed; or a newly added package has no
  repository, an unfamiliar maintainer, or was created days ago.
- **Fix:** commit the matching lockfile, remove ignore rules, switch CI to
  frozen installs chained (`&&`) with high-severity audit gating, remediate
  high/critical findings via parent upgrades or overrides rather than blind
  `audit fix --force`, and verify every new package name against official docs
  before installing.
- **Watch out:** package existence and high download counts do not prove a
  package is benign — they catch fabricated/squatted names, while lockfile diff
  reviews and audit gates cover the other half.

---

## If something came back "bad"

Fix order: **2, 4, and 12 first** (rotate exposed keys and remediate
compromised or high-severity dependencies — everything else is moot while a
live key is public or the dependency tree is untrusted), then **1, 5, 6, 9,
and 10** (all identity and data-access boundaries: open tables, browser-trusted
admin checks, cross-user IDOR, unvalidated `getSession()`, and view or
`SECURITY DEFINER` bypasses), then **3 and 11** (storage bucket privacy and
upload content validation), then **7 and 8** (paid-API caps and webhook
signature verification).

The rules pack in this repo (`cursor-rules.mdc` / `CLAUDE.md`) stops your AI
assistant from writing these problems into *new* code. For the state your
project is already in — dashboard-side policies, keys already in git history
— a one-time human pass is the reliable way to catch what's left. That's what
the [Go-Live Security & Cost-Cap Check](https://shisanyue950901-beep.github.io/security-checkup/)
does, and you can read a [full sample report](https://shisanyue950901-beep.github.io/security-checkup/sample-report.html)
before deciding whether it's worth it for your launch.
