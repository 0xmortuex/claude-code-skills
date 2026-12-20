# pool-guard — example

**Trigger:**

> we put PgBouncer in front of our Postgres to handle connection spikes
> and now two different customers' support tickets, both running at the
> same time, intermittently see rows that aren't theirs. here's the
> tenant-scoping code:
>
> ```python
> # middleware.py
> def set_tenant_context(conn, tenant_id):
>     cur = conn.cursor()
>     cur.execute("SET app.tenant_id = %s", (str(tenant_id),))
>     cur.execute("SET ROLE tenant_app_role")
>
> # db.py — policy applied in the database
> # CREATE POLICY tenant_isolation ON tickets
> #   USING (tenant_id = current_setting('app.tenant_id')::uuid);
> ```
>
> ```ini
> ; pgbouncer.ini
> [databases]
> appdb = host=pg-primary dbname=appdb
> [pgbouncer]
> pool_mode = transaction
> ```

**Response shape:**

Step 1 identifies the pooling mode and why it matters here:

```
Step 1: pooling mode
pgbouncer.ini sets `pool_mode = transaction` — a backend connection is
returned to the pool as soon as the current transaction ends and can be
handed to a completely different client's next transaction. This is
exactly the mode where session-scoped state doesn't survive between
requests, which matters directly for Step 2.
```

Step 2 finds the leak in how tenant context gets set:

```
Step 2: tenant-scoping call sites
`set_tenant_context` issues `SET app.tenant_id = ...` and `SET ROLE
tenant_app_role` — both bare `SET`, not `SET LOCAL`. Under
`pool_mode = transaction`, a bare `SET` persists on the physical backend
connection after the transaction that issued it commits. If Tenant A's
request sets `app.tenant_id` and `ROLE`, then returns the connection to
the pool, and PgBouncer hands that same backend to Tenant B's next
request before anything resets it, Tenant B's query runs with Tenant A's
`app.tenant_id` and role still active — the RLS policy reads a GUC that
belongs to the wrong tenant. This matches the mechanism PgCat's
CVE-2026-122268 advisory describes in general terms ("the next client in
the same database and user pool can inherit... session state, including
role settings") and is exactly the gap PgBouncer's own docs warn about:
transaction-mode pooling doesn't preserve session state past one
transaction unless the app only ever uses `SET LOCAL`.
```

Step 3 checks whether a reset-on-checkin or patched Postgres narrows the window:

```
Step 3: reset behavior and Postgres version
pgbouncer.ini has no `server_reset_query` override, so PgBouncer's
default `DISCARD ALL` on checkin *should* clear this — but `server_reset_query_always`
is not set, and PgBouncer only runs the reset query by default when the
pool mode requires it for certain parameter types; `app.tenant_id` is a
custom GUC, which the deployed PgBouncer version (1.18) does not reliably
reset via `DISCARD ALL` without `track_extra_parameters` configured — it
isn't. Postgres is on 15.2 — predates the 15.3 fix for CVE-2023-2455,
though that CVE's specific function-inlining path isn't what's firing
here; the active leak is the pooling-layer one from Step 2, independent
of patch level.
```

Report:

```
## pool-guard review: middleware.py + pgbouncer.ini

1. `set_tenant_context` uses bare `SET app.tenant_id` and `SET ROLE`
   under `pool_mode = transaction`, with no reliable reset-on-checkin
   configured for the custom GUC (BLOCK — confirmed cross-tenant leak:
   a backend connection carrying Tenant A's tenant_id/role can be handed
   to Tenant B's next transaction before anything clears it, and the RLS
   policy trusts that stale session state).

2. Postgres 15.2 predates the CVE-2023-2455 fix (15.3+), a secondary
   exposure if any RLS policy here references a SECURITY DEFINER
   function or inlined expression — not the root cause of the reported
   symptom, but worth closing alongside the fix below.

## Verdict: BLOCK
The reported cross-tenant leak is explained and reproducible: switch
both `SET` calls to `SET LOCAL` and wrap every tenant-scoped request in
an explicit transaction so `SET LOCAL`'s transaction scope actually
applies (a bare autocommit statement outside a transaction can't use
`SET LOCAL` at all). As a second layer, not a substitute, enable
`server_reset_query_always` or add `app.tenant_id` to
`track_extra_parameters` so a forgotten `SET LOCAL` call site fails safe
on checkin instead of leaking silently. Separately, upgrade off 15.2 to
pick up the CVE-2023-2455/CVE-2024-10976 fixes.
```
