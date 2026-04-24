# Running Instance Access For Agents

If an agent has access to a running SelfDB instance and the required environment credentials, it may operate against that live instance directly.

## Required Environment Contract

The agent may use a running instance only when all of the following are available through env vars or equivalent secret inputs:

- `SELFDB_BASE_URL` or an equivalent base URL for the running backend
- `SELFDB_API_KEY` or an equivalent API key
- `SELFDB_ADMIN_EMAIL` or an equivalent admin email
- `SELFDB_ADMIN_PASSWORD` or an equivalent admin password

If a project uses different env variable names, map them to those four values before making requests.

For example, a local SelfDB stack may expose `API_KEY`, `ADMIN_EMAIL`, and `ADMIN_PASSWORD` directly, while the base URL is derived from something like `BACKEND_PORT`, for example `http://localhost:$BACKEND_PORT`.

## Admin Token Flow For Live Instance Access

Use the admin credentials to obtain a bearer token from the running instance before calling admin-only routes such as `/sql/query`.

```bash
BASE_URL="${SELFDB_BASE_URL}"
API_KEY="${SELFDB_API_KEY}"
ADMIN_EMAIL="${SELFDB_ADMIN_EMAIL}"
ADMIN_PASSWORD="${SELFDB_ADMIN_PASSWORD}"

TOKEN=$(curl -fsS -X POST "$BASE_URL/users/token" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $API_KEY" \
  -d "{\"email\":\"$ADMIN_EMAIL\",\"password\":\"$ADMIN_PASSWORD\"}" \
  | node -e 'const fs = require("fs"); const data = JSON.parse(fs.readFileSync(0, "utf8")); if (!data.access_token) process.exit(1); process.stdout.write(data.access_token);')
```

## SQL Route Rules

Prefer the JS SDK for normal application work. Use `/sql/query` only for admin tasks that genuinely need direct SQL, such as controlled schema setup, migrations, or data repair.

```bash
curl -fsS -X POST "$BASE_URL/sql/query" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $API_KEY" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"query":"SELECT * FROM your_table LIMIT 10"}'
```

## Never Touch System Or Core Tables Via SQL Route

When using `/sql/query`, the agent must not modify SelfDB system tables or core SelfDB tables.

These tables are part of the platform internals and API contract. Changing them directly can break authentication, storage, table metadata, functions, webhooks, refresh-token handling, or other core API behavior.

Never `INSERT`, `UPDATE`, `DELETE`, `DROP`, `TRUNCATE`, or `ALTER` any of these:

Protected system tables:

- `system_config`
- `sql_history`
- `sql_snippets`
- `pg_catalog`
- `information_schema`

Core SelfDB tables that should also be treated as off-limits:

- `users`
- `tables`
- `buckets`
- `files`
- `functions`
- `webhooks`
- `function_executions`
- `webhook_deliveries`
- `function_logs`
- `refresh_tokens`

The backend already protects some system tables, but the agent should not attempt any of these mutations in the first place.

Read-only inspection can be acceptable when necessary for debugging or discovery, but agents should not mutate schema, data, constraints, indexes, or metadata for any protected system or core table through the SQL route.

Also avoid dangerous SQL patterns that the backend rejects for security reasons, including:

- `pg_read_file`
- `pg_write_file`
- `pg_ls_dir`
- `lo_import`
- `lo_export`
- `COPY ... TO PROGRAM`
- `COPY ... FROM PROGRAM`
- `EXECUTE FORMAT`

## Metadata Caveat When Using ALTER TABLE

`CREATE TABLE` through `/sql/query` is auto-registered in SelfDB table metadata, but `ALTER TABLE` does not automatically update `tables.table_schema` for you.

That means:

- prefer `selfdb.tables.columns.add/update/remove` when possible
- if you alter a user table directly through SQL, update the matching `tables.table_schema` metadata as part of the same migration
- never patch metadata for protected system tables or core SelfDB tables