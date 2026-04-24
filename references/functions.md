# SelfDB Functions Reference

Use this reference when the task involves SelfDB serverless functions, webhooks, schedules, or database-triggered automation.

## What Functions Are In SelfDB

SelfDB Functions are a platform capability backed by:

- backend function metadata and admin APIs
- a Deno TypeScript runtime
- runtime trigger registration for HTTP, webhook, schedule, event, and database flows

Important: there is no `selfdb.functions` module in `@selfdb/js-sdk` today.

Manage functions through the backend API and write Deno TypeScript handler code for the runtime.

If you are operating against a real instance, read `AGENT_ACCESS_AND_GUARDRAILS.MD` before making admin calls.

## Function Lifecycle

### 1. Create Or Update Metadata

Functions are created and updated through the backend admin API.

Relevant fields:

- `name`
- `code`
- `description`
- `timeout_seconds`
- `env_vars`

Rules:

- function names must start with a letter
- allowed characters are letters, numbers, underscores, and hyphens
- timeout must stay between `5` and `300` seconds

### 2. Deploy To The Runtime

Creating or updating metadata does not make the function live by itself.

Deploy through:

```text
POST /functions/{function_id}/deploy
```

On deploy, the runtime writes the function file, writes env vars if present, and reloads the registry.

### 3. Redeploy After Code Or Env Changes

This is required.

- code changes update metadata and reset deployment status
- env var updates only update metadata
- neither change reaches the runtime until deploy runs again

## Backend Endpoints To Know

| Endpoint | Purpose |
|---|---|
| `POST /functions/` | Create function metadata |
| `GET /functions/` | List functions |
| `GET /functions/{id}` | Read one function |
| `PATCH /functions/{id}` | Update function metadata |
| `POST /functions/{id}/deploy` | Deploy or redeploy |
| `PUT /functions/{id}/env` | Replace env vars |
| `GET /functions/{id}/executions` | Inspect execution history |
| `GET /functions/{id}/logs` | Inspect captured logs |
| `POST /webhooks/` | Create webhook resource linked to a function |
| `POST /webhooks/trigger/{token}` | Public webhook ingress |
| `GET /webhooks/{id}/deliveries` | Inspect webhook deliveries |

## Function File Contract

The runtime loads Deno TypeScript modules with a default export.

Supported exports:

```typescript
export const description = 'Optional description';

export const triggers = [
  { type: 'http', method: 'POST' },
];

export const runOnce = true;

export default async function(request, context) {
  return { success: true };
}
```

### Required Export

```typescript
export default async function(request, context) {
  // logic here
}
```

If the module does not export a default function, the runtime will not register it.

### Optional Exports

- `description`
- `triggers`
- `runOnce`

## Request And Context

### Safe Mental Model

Treat `request` as request-like, not always as a full browser `Request`.

Across trigger types, the runtime consistently provides:

- `request.method`
- `request.headers`
- `request.json()` for payload-bearing flows
- sometimes `request.text()`

Direct HTTP execution receives a real `Request`. Database, event, schedule, and internal webhook/invoke paths often use lighter request-like objects.

### Context Shape

```typescript
interface FunctionContext {
  env: Record<string, string>;
  callBackend: (path: string, options?: RequestInit) => Promise<unknown>;
}
```

Use `context.env` for secrets.

Use `context.callBackend()` for internal SelfDB API work. It automatically carries runtime auth and execution headers.

## Return Values

You can return either:

### A `Response`

```typescript
return new Response(JSON.stringify({ ok: true }), {
  status: 201,
  headers: { 'Content-Type': 'application/json' },
});
```

### A Plain Object

```typescript
return {
  success: true,
  message: 'Done',
};
```

Thrown errors become failed executions.

## Trigger Types

### HTTP

```typescript
export const triggers = [{ type: 'http', method: ['GET', 'POST'] }];
```

Notes:

- if `triggers` is omitted, SelfDB adds a default HTTP trigger
- if `method` is omitted, the runtime allows common methods
- routing is name-based, so a function named `send-email` runs at `/send-email`

Example:

```typescript
export const description = 'Simple health endpoint';
export const triggers = [{ type: 'http', method: 'GET' }];

export default async function(request) {
  return {
    success: true,
    method: request.method,
    now: new Date().toISOString(),
  };
}
```

### Webhooks

Webhooks are separate backend resources that point to a function.

Public ingress happens through:

```text
POST /webhooks/trigger/{webhook_token}
```

Behavior:

- provider signatures are verified at backend ingress
- Stripe uses `Stripe-Signature`
- generic HMAC senders use `X-Webhook-Signature`
- failed function runs are recorded as failed deliveries

Example handler:

```typescript
export const description = 'Handle Stripe checkout completion';

export default async function(request, context) {
  const event = await request.json();

  if (event.type !== 'checkout.session.completed') {
    return { success: true, ignored: true };
  }

  const session = event.data?.object ?? {};

  await context.callBackend('/users/', {
    method: 'POST',
    body: JSON.stringify({
      email: session.customer_email,
      password: 'temporary-password',
      first_name: session.customer_details?.name ?? 'New',
      last_name: 'User',
    }),
  });

  return { success: true, email: session.customer_email };
}
```

### Schedules

```typescript
export const triggers = [
  { type: 'schedule', cron: '0 * * * *' },
];
```

Important limitation:

- current parser expects five fields
- each field should be `*` or a single integer
- do not rely on ranges, lists, or advanced cron syntax

### Database Triggers

```typescript
export const triggers = [
  {
    type: 'database',
    table: 'orders',
    operations: ['INSERT', 'UPDATE'],
    channel: 'orders_changes',
  },
];
```

Behavior:

- default channel is `${table}_changes` if omitted
- runtime listens with PostgreSQL `LISTEN/NOTIFY`
- the payload is available through `await request.json()`

Example:

```typescript
export default async function(request) {
  const payload = await request.json();
  const rowId = payload?.data?.id ?? payload?.old_data?.id;

  return {
    success: true,
    operation: payload?.operation,
    rowId,
  };
}
```

Keep payloads small. If you need full row data, fetch it through `context.callBackend()`.

### Events

```typescript
export const triggers = [
  { type: 'event', event: 'billing.invoice.paid' },
];
```

The runtime event bus passes the event payload through `await request.json()`.

### One-Time Bootstrap

```typescript
export const runOnce = true;

export default async function(_request, context) {
  await context.callBackend('/tables/', { method: 'GET' });
  return { success: true };
}
```

Important caveat:

- `runOnce` completion is tracked in memory by the runtime
- after restart or full reload, the function can become eligible again
- bootstrap logic must be idempotent

## Practical Rules

1. Do not invent a `selfdb.functions` SDK client.
2. Always export a default handler.
3. Use `context.env` for secrets and `context.callBackend()` for internal SelfDB requests.
4. Redeploy after code or env changes.
5. Keep trigger payloads small and fetch large records lazily.
6. Make `runOnce` logic safe to execute more than once.