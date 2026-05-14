# SelfDB Agent Skill

The SelfDB Agent Skill teaches coding agents how to build real applications and automations on top of SelfDB without guessing the platform model.

It is designed for tasks involving:

- SelfDB authentication and built-in users
- tables, schemas, and row-level data operations
- buckets, files, and storage workflows
- realtime subscriptions
- SelfDB Functions, webhooks, schedules, and database-triggered automation
- live-instance admin access with guardrails

## Supported SDKs

This skill covers the three main SelfDB SDKs, which share the same core platform model:

- TypeScript SDK: `@selfdb/js-sdk`
  - https://github.com/Selfdb-io/js-sdk
- Swift/iOS SDK: `selfdb-ios`
  - https://github.com/Selfdb-io/selfdb-ios
- Python SDK: `selfdb-py`
  - https://github.com/Selfdb-io/selfdb-py

The APIs are conceptually aligned across these SDKs. The main differences are language-level syntax, naming conventions, and model wrappers.

## What The Skill Enforces

This skill is opinionated about the platform rules that agents tend to get wrong:

- do not create a custom `users` table because SelfDB already manages users internally
- use `tableId` for row-level table data operations
- use `bucketId` for uploads and `bucketName + path` for downloads
- treat SelfDB Functions as a backend API + Deno runtime feature, not as a `selfdb.functions` SDK module
- use authenticated `GET /tables` as the default way to discover existing application tables on a live instance
- distinguish registered application tables from raw PostgreSQL tables and SelfDB core/system tables when reporting live state
- use `/sql/query` only for real admin tasks and avoid mutating protected platform tables

## Skill Contents

```text
selfdb-agent-skill/
  SKILL.md
  README.md
  AGENT_ACCESS_AND_GUARDRAILS.MD
  references/
    sdk.md
    functions.md
    examples.md
```

### File Guide

- `SKILL.md`
  - Main entry point and trigger description for agent skill discovery
- `AGENT_ACCESS_AND_GUARDRAILS.MD`
  - Rules for live SelfDB instances, admin auth flows, and SQL safety
- `references/sdk.md`
  - Cross-SDK guidance for TypeScript, Swift/iOS, and Python
- `references/functions.md`
  - SelfDB Functions lifecycle, handler contract, triggers, and deployment model
- `references/examples.md`
  - Copy-paste oriented snippets across SDK and function workflows

## How Agents Should Use It

Recommended loading flow:

1. Trigger from `SKILL.md` whenever the task is clearly about SelfDB.
2. Read `references/sdk.md` for Auth, Tables, Storage, or Realtime work.
3. Read `references/functions.md` for cloud functions, webhooks, schedules, or database-triggered logic.
4. Read `references/examples.md` when a concrete implementation pattern is needed quickly.
5. Read `AGENT_ACCESS_AND_GUARDRAILS.MD` before operating against a live instance or using `/sql/query`.

## Live Discovery Rules

When the task is to inspect what currently exists on a running SelfDB instance:

1. Use authenticated `GET /tables` first for the registered application-table list.
2. Use authenticated `GET /tables/count` if the user only needs the count.
3. Use `/sql/query` with `information_schema` only when the user explicitly asks for raw PostgreSQL schema inspection, migration debugging, or a registry-versus-schema parity audit.
4. Do not compare a live instance against local draft SQL files unless the user explicitly asks whether the live instance matches those drafts.

## Table Categories

- Registered application tables: table resources returned by authenticated `GET /tables`; this is the default answer for "what tables exist in SelfDB?"
- Raw PostgreSQL tables: physical tables visible through `information_schema`; this includes application tables plus SelfDB core/system tables
- SelfDB core/system tables: platform-managed tables such as `users`, `tables`, `buckets`, `files`, `functions`, `webhooks`, and related internals; treat these as infrastructure rather than user application tables

