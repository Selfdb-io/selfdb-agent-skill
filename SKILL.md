---
name: selfdb-agent-skill
description: Use this skill whenever the task involves SelfDB, @selfdb/js-sdk, selfdb-ios, selfdb-py, SelfDB Functions, or building apps and automation on a SelfDB backend. Covers Auth, Tables, Storage, Realtime, and SelfDB Functions via backend APIs, including webhooks, schedules, and database triggers. Do not create a custom users table because SelfDB manages users internally via selfdb.auth.users.
---

# SelfDB Agent Skill

Use this skill for application code, backend workflows, automations, and operational tasks built on top of SelfDB.

## What This Skill Covers

- TypeScript, Swift/iOS, and Python SelfDB SDKs
- SelfDB Auth and built-in users
- Tables and data operations
- Storage buckets and files
- Realtime subscriptions
- SelfDB Functions and webhooks
- Live-instance guardrails for agents

## Load The Right Reference

Use the smallest reference that matches the job:

1. For Auth, Tables, Storage, or Realtime work, read `references/sdk.md`.
2. For function handlers, webhook integrations, schedules, or database triggers, read `references/functions.md`.
3. For concrete copy-paste patterns, read `references/examples.md`.
4. If you are using a running SelfDB instance, admin credentials, `/tables`, or `/sql/query`, read `AGENT_ACCESS_AND_GUARDRAILS.MD` first.

## SDK Parity Rule

SelfDB currently has multiple SDKs with the same core platform model:

- TypeScript: `@selfdb/js-sdk`
- Swift/iOS: `selfdb-ios`
- Python: `selfdb-py`

SDK source repositories:

- TypeScript SDK: [https://github.com/Selfdb-io/js-sdk](https://github.com/Selfdb-io/js-sdk)
- Swift/iOS SDK: [https://github.com/Selfdb-io/selfdb-ios](https://github.com/Selfdb-io/selfdb-ios)
- Python SDK: [https://github.com/Selfdb-io/selfdb-py](https://github.com/Selfdb-io/selfdb-py)

If the bundled references are not enough for a language-specific task, fetch directly from the relevant SDK repository before guessing API details.

Treat them as feature-parity SDKs for Auth, Tables, Storage, and Realtime.

The main differences are language-level syntax and naming conventions:

- TypeScript uses the JS SDK shape and camelCase
- Swift uses typed payload models, async/await, and Swift naming
- Python uses async APIs with snake_case naming

The resource model stays the same even when method signatures differ slightly.

## Non-Negotiables

1. Do not create a `users` table. SelfDB manages users internally via `selfdb.auth.users`.
2. Use `user_id` columns in application tables when you need ownership links to SelfDB users.
3. For table data operations, resolve and use `tableId`, not table name.
4. For file uploads, resolve and use `bucketId`. For downloads, use `bucketName` plus `path`.
5. Login before using Realtime in authenticated flows.
6. Do not invent a `selfdb.functions` SDK module. Functions are managed through the backend API and executed by the SelfDB Deno runtime.
7. After changing function code or function env vars, redeploy the function.
8. Keep trigger payloads small for database and event-driven flows. Prefer IDs plus follow-up fetches over oversized payloads.
9. For live discovery of existing application tables, use authenticated `GET /tables` before reaching for raw SQL.
10. Distinguish registered application tables, raw PostgreSQL tables, and SelfDB core/system tables when describing live instance state.
11. Prefer the JS SDK for normal app work. Use `/sql/query` only for genuine admin workflows that need SQL, or when the user explicitly asks for raw schema inspection or registry-versus-schema parity checks.
12. Never mutate SelfDB system or core platform tables through the SQL route.
13. Do not compare a live instance against local draft schema files unless the user explicitly asks for a migration or parity audit.

## Recommended Workflow

1. Identify whether the task is SDK work, function runtime work, or live-instance admin work.
2. If the task is live-instance discovery, decide whether the user wants registered application tables or raw PostgreSQL schema details.
3. Read the narrowest reference file that fits that task.
4. Implement using stable SelfDB primitives instead of ad hoc API guesses.
5. Preserve the built-in user model and resource ID rules.
6. If operating against a live instance, follow the guardrails before issuing admin or SQL calls.

## Practical Decision Rules

- If the user says "SelfDB" and wants app/backend code, this skill should trigger.
- If the task mentions `@selfdb/js-sdk`, `selfdb-ios`, `selfdb-py`, tables, buckets, storage, or realtime subscriptions, use this skill.
- If the task mentions cloud functions, webhooks, cron, scheduled jobs, or database-triggered logic in SelfDB, use this skill.
- If the user asks what tables currently exist in SelfDB, default to authenticated `GET /tables` and return the registered application tables unless they explicitly ask for raw schema inspection.
- If the user asks whether the live instance matches local SQL files, treat that as a parity audit and only then compare live state against draft schema files or `information_schema`.
- If the task is generic frontend styling or branding with no SelfDB integration, use a different skill.

## Reference Files

- `references/sdk.md` - SelfDB SDK usage patterns and constraints
- `references/functions.md` - SelfDB Functions authoring and deployment model
- `references/examples.md` - Concrete implementation examples
- `AGENT_ACCESS_AND_GUARDRAILS.MD` - Live-instance admin and SQL guardrails