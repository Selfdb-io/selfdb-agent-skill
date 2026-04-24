# SelfDB Examples

Use these examples as starting points when the user needs working patterns quickly.

## SDK Parity Snapshot

Use these language mappings when the user is not working in TypeScript:

- TypeScript: `@selfdb/js-sdk`
- Swift / iOS: `selfdb-ios`
- Python: `selfdb-py`

The backend resources are the same across all three. Translate syntax, not architecture.

## Client Setup And ID Helpers

```typescript
import { SelfDB } from '@selfdb/js-sdk';

export const selfdb = new SelfDB({
  baseUrl: process.env.SELFDB_BASE_URL!,
  apiKey: process.env.SELFDB_API_KEY!,
});

const tableIdCache: Record<string, string> = {};
const bucketIdCache: Record<string, string> = {};

export async function getTableId(tableName: string): Promise<string> {
  if (tableIdCache[tableName]) return tableIdCache[tableName];
  const tables = await selfdb.tables.list({ search: tableName, limit: 100 });
  const table = tables.find((entry) => entry.name === tableName);
  if (!table) throw new Error(`Table "${tableName}" not found`);
  tableIdCache[tableName] = table.id;
  return table.id;
}

export async function getBucketId(bucketName: string): Promise<string> {
  if (bucketIdCache[bucketName]) return bucketIdCache[bucketName];
  const buckets = await selfdb.storage.buckets.list({ search: bucketName, limit: 100 });
  const bucket = buckets.find((entry) => entry.name === bucketName);
  if (!bucket) throw new Error(`Bucket "${bucketName}" not found`);
  bucketIdCache[bucketName] = bucket.id;
  return bucket.id;
}
```

## Swift Client Setup

```swift
import SelfDB

let selfdb = SelfDB(
  baseUrl: "http://localhost:8000",
  apiKey: "your-api-key"
)

let tokens = try await selfdb.auth.login(
  email: "jane@example.com",
  password: "password123"
)

let me = try await selfdb.auth.me()
```

## Python Client Setup

```python
from selfdb import SelfDB

selfdb = SelfDB(
  base_url="http://localhost:8000",
  api_key="your-api-key",
)

await selfdb.auth.login(email="jane@example.com", password="password123")
me = await selfdb.auth.me()
```

## Create A User And User-Owned Table Row

```typescript
const user = await selfdb.auth.users.create({
  email: 'jane@example.com',
  password: 'password123',
  firstName: 'Jane',
  lastName: 'Doe',
});

const postsTable = await selfdb.tables.create({
  name: 'posts',
  public: false,
  table_schema: {
    id: { type: 'uuid', nullable: false },
    user_id: { type: 'uuid', nullable: false },
    title: { type: 'text', nullable: false },
    body: { type: 'text', nullable: true },
  },
});

const post = await selfdb.tables.data.insert(postsTable.id, {
  id: crypto.randomUUID(),
  user_id: user.id,
  title: 'First Post',
  body: 'Created with SelfDB',
});
```

## Query Table Data

```typescript
const tableId = await getTableId('posts');

const results = await selfdb.tables.data
  .query(tableId)
  .search('first')
  .sort('title', 'asc')
  .page(1)
  .pageSize(20)
  .execute();
```

## Upload And Download A File

```typescript
const bucketId = await getBucketId('avatars');

const upload = await selfdb.storage.files.upload(bucketId, {
  filename: 'avatar.png',
  data: new Uint8Array([1, 2, 3]),
  path: 'users/jane/avatar.png',
  contentType: 'image/png',
});

const file = await selfdb.storage.files.get(upload.file_id);
const bucket = await selfdb.storage.buckets.get(file.bucket_id!);

const bytes = await selfdb.storage.files.download({
  bucketName: bucket.name,
  path: file.path!,
});
```

## Realtime Subscription

```typescript
await selfdb.realtime.connect();

const channel = selfdb.realtime.channel('table:posts');

channel
  .on('INSERT', (payload) => console.log('insert', payload.new))
  .on('UPDATE', (payload) => console.log('update', payload.new))
  .on('DELETE', (payload) => console.log('delete', payload.old));

await channel.subscribe();
```

## Simple HTTP Function

```typescript
export const description = 'Health check endpoint';
export const triggers = [{ type: 'http', method: 'GET' }];

export default async function(request, context) {
  return {
    success: true,
    method: request.method,
    envLoaded: Object.keys(context.env),
  };
}
```

## Webhook Function That Creates A User

```typescript
export const description = 'Create a user from a checkout webhook';

export default async function(request, context) {
  const event = await request.json();
  const session = event.data?.object ?? {};

  const createdUser = await context.callBackend('/users/', {
    method: 'POST',
    body: JSON.stringify({
      email: session.customer_email,
      password: 'temporary-password',
      first_name: 'New',
      last_name: 'Customer',
    }),
  });

  return {
    success: true,
    createdUser,
  };
}
```