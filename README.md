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

## Publishing Later With `npx skills add`

This folder is already structured to become the **root of a public single-skill repository** later.

Once copied into a public GitHub repository root, users will be able to install it with:

```bash
npx skills add <owner>/<repo>
```

Useful commands once it is public:

```bash
# Show discovered skills in the repo
npx skills add <owner>/<repo> --list

# Install the skill non-interactively for a specific agent
npx skills add <owner>/<repo> --skill selfdb-agent-skill -a claude-code -g -y
```

## How To Publish Later

1. Create a new public GitHub repository.
2. Copy the contents of this folder into the root of that repository.
3. Push the repository.
4. Share the install command `npx skills add <owner>/<repo>`.

## If You Later Want A Multi-Skill Repo

Move this package under `skills/selfdb-agent-skill/` and keep the `SKILL.md` frontmatter name as `selfdb-agent-skill`.

Users can then install it with either:

```bash
npx skills add <owner>/<repo> --skill selfdb-agent-skill
```

or a direct path:

```bash
npx skills add https://github.com/<owner>/<repo>/tree/main/skills/selfdb-agent-skill
```

## Notes

- `SKILL.md` is the file skill installers and agents discover first.
- The frontmatter `name` should remain lowercase kebab-case.
- The references are split intentionally so agents load only the narrow documentation they need.