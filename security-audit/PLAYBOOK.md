# Security audit playbook

A repeatable pass for the PlayStation shop system and for any build that looks like it: a Cloudflare Worker serving a page, Supabase (Postgres + Auth) behind it, a small set of browser-facing logins.

Written after the 2026-12-25 audit of the PlayStation shop system, which found and closed a critical database exposure.

Read this with the sources in [SOURCES.md](SOURCES.md). The method and the severity rules come from the Cloudflare skill; the checklists come from the Anthropic and Bitwarden skills; the requirement numbering comes from OWASP ASVS 5.0.0 (`asvs-5.0.0.csv` next to this file).

---

## 1. Scope the target

Answer these before touching anything, and write the answers down:

- Live URL and what serves it (Cloudflare Worker? Pages? Vercel?).
- Where the source actually lives. **Do not assume the repo is the deployed code.** On ps-shop the GitHub repo held an old local Python server while the live worker existed only in the build agent's workspace. If the repo does not match the live behaviour, say so in the report and audit the live system black-box.
- The Supabase project ref (it appears in the page source and in the worker's fetch calls).
- Who logs in: how many logins, what each one can see.

## 2. Black-box gate tests

No credentials needed. Every one of these must redirect or 401.

```bash
B=https://<host>
curl -sS -o /dev/null -w '%{http_code} -> %{redirect_url}\n' $B/
for p in api/state api/me api/health api/branches owner robots.txt; do
  curl -sS -o /dev/null -w "$p %{http_code} -> %{redirect_url}\n" $B/$p
done
# forged session cookie must be rejected, not just absent
curl -sS -o /dev/null -w '%{http_code}\n' $B/owner -H 'Cookie: ps_owner=9999999999999.deadbeef'
```

What good looks like: 302 to `/login` for every path, forged cookie treated exactly like no cookie.

## 3. Secret exposure

```bash
# in the repo
grep -rInE 'service_role|sb_secret|client_secret|BEGIN (RSA|OPENSSH)|password\s*=\s*"[^"]{6,}"' . | grep -v '^./.git/'
# in the served page (open it in the browser and grep documentElement.outerHTML)
```

Note the difference between a secret and a public key. A Supabase **anon** key is meant to be public; it is only dangerous because of what the database lets it do. A `service_role` key, a DB password or a Tuya client secret in a client bundle or a public repo is a finding on its own.

## 4. The database exposure test (this is the check that caught the hole)

The anon key is public by design, so **row level security is the only thing standing between the internet and the data**. Test it as an outsider: use the key exactly as found in the page or repo, with no user session.

Put the key in a file, never on a command line or in the report.

```bash
K=$(cat anon.key)
B="https://<ref>.supabase.co/rest/v1"
H1="apikey: $K"; H2="Authorization: Bearer $K"

# does the table exist at all
curl -sS "$B/branches?select=*&limit=1" -H "$H1" -H "$H2" -w '\nHTTP %{http_code}\n'

# THE decisive probe: an INSERT that cannot succeed on its own merits
curl -sS -X POST "$B/expenses" -H "$H1" -H "$H2" -H 'Content-Type: application/json' \
  -d '{"branch_id":1,"amount":1}' -w '\nHTTP %{http_code}\n'

# are the login-control RPCs reachable
curl -sS -X POST "$B/rpc/gate_check" -H "$H1" -H "$H2" -H 'Content-Type: application/json' -d '{"p_ip":"probe"}'
```

Reading the answers:

| Response | Meaning |
| --- | --- |
| `401` / `403` with code `42501` "new row violates row-level security policy" | Protected. Good. |
| `400` with a constraint error (`23502`, `23505`, `22P02`, `428C9`) | **The insert passed security and hit the table's own rules. RLS is off. Finding.** |
| `204` on PATCH/DELETE | **Not proof of anything.** With RLS on, an anonymous request matches zero rows and also returns 204. Only trust an INSERT, or read the catalogue. |
| `200` with rows | Readable by outsiders. Finding, unless the table is deliberately public. |
| `200` with `[]` | Ambiguous: empty table, or RLS filtering. Go to the catalogue. |

### Authoritative check: read the catalogue

Run this in the Supabase SQL editor (dashboard → SQL Editor). It is the ground truth for the whole project at once.

```sql
select c.relname as tbl, c.relrowsecurity as rls,
       coalesce((select string_agg(p.polname, ',') from pg_policy p where p.polrelid = c.oid), '-') as policies,
       coalesce((select string_agg(g.grantee || ':' || g.privilege_type, ',')
                   from information_schema.role_table_grants g
                  where g.table_schema = 'public' and g.table_name = c.relname
                    and g.grantee in ('anon','authenticated')), '-') as grants
  from pg_class c join pg_namespace n on n.oid = c.relnamespace
 where n.nspname = 'public' and c.relkind in ('r','v')
 order by 1;
```

`rls = false` means the table is open to anyone holding the anon key, whatever the grants say.

Then confirm the functions are `security definer` (they must be, if the app relies on them instead of table access):

```sql
select p.proname, p.prosecdef from pg_proc p join pg_namespace n on n.oid = p.pronamespace
 where n.nspname = 'public' order by 1;

select tablename, policyname, roles::text, cmd, coalesce(qual,'-') as using_expr, coalesce(with_check,'-') as with_check
  from pg_policies where schemaname = 'public' order by tablename;
```

Every policy should gate on a membership check (`is_member(shop_id)` or equivalent). A policy that is `using (true)` for `anon` is a deliberate public read and must be justified.

## 5. The fix, and the shape it must keep

Minimal and safe: turn RLS on everywhere it is off, then open exactly the reads the server needs.

```sql
do $$
declare t text;
begin
  for t in select c.relname from pg_class c join pg_namespace n on n.oid = c.relnamespace
            where n.nspname = 'public' and c.relkind = 'r' and not c.relrowsecurity
  loop
    execute format('alter table public.%I enable row level security', t);
  end loop;
end $$;

-- the one deliberate public read the worker needs to draw the branch switcher
drop policy if exists anon_read_branches on public.branches;
create policy anon_read_branches on public.branches for select to anon using (true);
```

Before running anything that changes the database, list what the **server** reads directly with the anon key (grep the worker for `/rest/v1/`). Every table in that list needs a policy or the app breaks. Everything else can stay closed.

Verify, in this order:

1. INSERT into a closed table → 401 `42501`.
2. A formerly leaking read (e.g. `gate_attempts`) → empty.
3. The deliberately public read → still 200.
4. The RPCs the app calls → still answer.
5. Log in through the real UI (both the cashier gate and the owner area) and confirm the pages still render with real data.

## 6. Authentication and sessions

- Cookie flags: `HttpOnly`, `Secure`, `SameSite`. Present on ps-shop.
- How the cookie is signed: HMAC over the expiry, plus a role prefix (`"owner:" + exp`) so one session type cannot be replayed as another. Check the prefix actually differs per role.
- Lifetime and revocation: a 30-day stateless cookie survives a password change. Flag it, and prefer a token version column or a short lifetime.
- Password storage: `sha256(salt + password)` is not a password hash (ASVS V11.4.2). Use PBKDF2 (available in Workers via Web Crypto) or scrypt.
- Comparison: constant-time (`crypto.subtle.timingSafeEqual` / `hmac.compare_digest`), not `===`.
- Lockout: keyed on a trusted IP header (`cf-connecting-ip`), and the attempt ledger must not be writable by the client. On ps-shop the ledger was a table the anon key could delete from, which defeated the lockout.
- Supabase Auth: check `GET /auth/v1/settings` for `disable_signup`. Public signup on a private shop app is an open door even when every policy is correct.

## 7. Authorization separation

- Enumerate every login and prove they are separate: a cashier cookie must not open the owner area, and vice versa. Test with a forged or swapped cookie.
- For each server route and each RPC, ask: who can call it, and what does it check? A shared static token inside a function body protects the data but is a single secret away from a full financial read; note it.
- `security definer` functions bypass RLS by design. That is correct here, but it means the membership check inside the function is the only control. Read each one.

## 8. Input handling and headers

- Any `innerHTML` built from database or user text needs an escape helper. Check the page for `function esc(` and for interpolations that skip it.
- Headers worth having: `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Cache-Control: no-store` on authenticated pages (all present on ps-shop), plus `Strict-Transport-Security` and a `Content-Security-Policy` (missing).

## 9. Report shape

Rank with the anchors from the Cloudflare skill: **critical** = unauthenticated full data-store access or takeover; **high** = an explicit control fully defeated with real consequences; **medium** = real but narrow or needs preconditions; **low** = internals or minimal gain.

For each finding: the lower-trust principal, the request or code line that proves it, the resource affected, and the smallest fix. Separate "confirmed" from "could not verify" and say what would settle it. Map the pass to ASVS requirement IDs so the next run can diff against it.

## 10. Lessons from the first run

1. `204` from PostgREST proves nothing. Only an INSERT, or the catalogue, does.
2. A public anon key is not a finding by itself. `rls = false` is.
3. The repo is not the deployment. Say which one you audited.
4. The Supabase SQL editor is a Monaco editor: set the model with `window.monaco.editor.getModels()[0].setValue(sql)`, click the button whose text starts with `Run`, and click `Run query` in the confirmation dialog that appears for destructive statements.
5. Never print a secret to find out whether it is strong. Read its length or ask the owner of the code.
6. Any new table the build agent creates reopens the hole unless it enables RLS in the same migration.
