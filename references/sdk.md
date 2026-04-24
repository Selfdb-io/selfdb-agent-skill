# SelfDB SDK Reference

Use this reference when the task is normal application work built on top of SelfDB.

## SDK Variants

SelfDB currently has three primary SDK variants that follow the same backend resource model:

- TypeScript: `@selfdb/js-sdk`
- Swift/iOS: `selfdb-ios`
- Python: `selfdb-py`

The feature model is the same across them:

- Auth
- Tables
- Storage
- Realtime

The main differences are language syntax, naming conventions, and payload wrapper types.

Use the TypeScript patterns in this document as the default mental model, then adapt them to Swift or Python syntax when the user is working in those environments.

## Client Setup

### TypeScript

```typescript
import { SelfDB } from '@selfdb/js-sdk';

const selfdb = new SelfDB({
  baseUrl: process.env.SELFDB_BASE_URL!,
  apiKey: process.env.SELFDB_API_KEY!,
  timeout: 30000,
});
```

### Swift / iOS

```swift
import SelfDB

let selfdb = SelfDB(
    baseUrl: "http://localhost:8000",
    apiKey: "your-api-key"
)
```

### Python

```python
from selfdb import SelfDB

selfdb = SelfDB(
    base_url="http://localhost:8000",
    api_key="your-api-key",
)
```

## Language Mapping Rules

Use these translation rules when moving between SDKs:

- TypeScript and Swift generally use camelCase property names for model fields
- Python generally uses snake_case method and field names
- Swift frequently wraps request bodies in explicit model types such as `TableCreate`, `BucketCreate`, or `UserCreate`
- Python also uses model objects for some APIs, but the concepts match the TypeScript SDK
- Resource IDs and backend behavior stay the same across SDKs

## Built-In Users Model

SelfDB already has a built-in users table.

Do not create your own `users` table.

Use `selfdb.auth.users` for user management, and use `user_id` columns in your own tables when you need ownership or profile relationships.

Built-in user shape:

```typescript
interface UserRead {
  id: string;
  email: string;
  firstName: string;
  lastName: string;
  role: 'USER' | 'ADMIN';
  createdAt: string;
  updatedAt: string;
}
```

## Auth

### TypeScript

```typescript
const tokens = await selfdb.auth.login({
  email: 'user@example.com',
  password: 'password123',
});

const me = await selfdb.auth.me();

const refreshed = await selfdb.auth.refresh({
  refreshToken: tokens.refresh_token,
});

await selfdb.auth.logout({ refreshToken: tokens.refresh_token });
await selfdb.auth.logoutAll();

const { count } = await selfdb.auth.count({ search: 'john' });
```

### Swift / iOS

```swift
let tokens = try await selfdb.auth.login(
    email: "user@example.com",
    password: "password123"
)

let me = try await selfdb.auth.me()
let refreshed = try await selfdb.auth.refresh(refreshToken: tokens.refreshToken)

try await selfdb.auth.logout(refreshToken: tokens.refreshToken)
try await selfdb.auth.logoutAll()

let count = try await selfdb.auth.count(search: "john")
```

### Python

```python
await selfdb.auth.login(email="user@example.com", password="password123")

me = await selfdb.auth.me()
await selfdb.auth.refresh()
await selfdb.auth.logout()
await selfdb.auth.logout_all()
```

### User Management

### TypeScript

```typescript
const user = await selfdb.auth.users.create({
  email: 'new@example.com',
  password: 'password123',
  firstName: 'New',
  lastName: 'User',
  role: 'USER',
});

const users = await selfdb.auth.users.list({ limit: 25, search: 'new' });
const oneUser = await selfdb.auth.users.get(user.id);

const updatedUser = await selfdb.auth.users.update(user.id, {
  firstName: 'Updated',
});

await selfdb.auth.users.delete(user.id);
```

### Swift / iOS

```swift
let user = try await selfdb.auth.users.create(payload: UserCreate(
  email: "new@example.com",
  password: "password123",
  firstName: "New",
  lastName: "User"
))

let users = try await selfdb.auth.users.list(limit: 25)
let oneUser = try await selfdb.auth.users.get(user.id)

let updatedUser = try await selfdb.auth.users.update(user.id, payload: UserUpdate(
  firstName: "Updated"
))

try await selfdb.auth.users.delete(user.id)
```

### Python

```python
from selfdb.models import UserCreate

user = await selfdb.auth.users.create(UserCreate(
  email="new@example.com",
  password="password123",
))

users = await selfdb.auth.users.list()
await selfdb.auth.users.delete(user.id)
```

## Tables

### Critical Rule: Data Operations Use `tableId`

Table CRUD can use names during creation and listing, but row-level data APIs require `tableId`, not table name.

That rule is true across TypeScript, Swift, and Python.

Use a resolver like this:

```typescript
const tableIdCache: Record<string, string> = {};

async function getTableId(tableName: string): Promise<string> {
  if (tableIdCache[tableName]) return tableIdCache[tableName];

  const tables = await selfdb.tables.list({ search: tableName, limit: 100 });
  const table = tables.find((entry) => entry.name === tableName);
  if (!table) throw new Error(`Table "${tableName}" not found`);

  tableIdCache[tableName] = table.id;
  return table.id;
}
```

### Table Lifecycle

### TypeScript

```typescript
const table = await selfdb.tables.create({
  name: 'posts',
  public: false,
  table_schema: {
    id: { type: 'uuid', nullable: false },
    user_id: { type: 'uuid', nullable: false },
    title: { type: 'text', nullable: false },
    body: { type: 'text', nullable: true },
    published: { type: 'boolean', nullable: true, default: false },
    metadata: { type: 'jsonb', nullable: true },
  },
});

const tables = await selfdb.tables.list({ limit: 100 });
const sameTable = await selfdb.tables.get(table.id);

await selfdb.tables.update(table.id, {
  realtime_enabled: true,
});

await selfdb.tables.delete(table.id);
```

### Swift / iOS

```swift
let table = try await selfdb.tables.create(payload: TableCreate(
  name: "posts",
  tableSchema: [
    "id": ColumnSchema(type: "uuid", nullable: false),
    "user_id": ColumnSchema(type: "uuid", nullable: false),
    "title": ColumnSchema(type: "text", nullable: false)
  ],
  public: false
))

let tables = try await selfdb.tables.list()
let sameTable = try await selfdb.tables.get(table.id)

try await selfdb.tables.update(table.id, payload: TableUpdate(realtimeEnabled: true))
try await selfdb.tables.delete(table.id)
```

### Python

```python
from selfdb.models import TableCreate, ColumnDefinition

table = await selfdb.tables.create(TableCreate(
  name="posts",
  columns=[
    ColumnDefinition(name="id", type="UUID", primary_key=True),
    ColumnDefinition(name="title", type="TEXT"),
  ],
  public=False,
))

tables = await selfdb.tables.list()
await selfdb.tables.delete(table.id)
```

### Column Operations

```typescript
await selfdb.tables.columns.add(table.id, {
  name: 'slug',
  type: 'text',
  nullable: true,
});

await selfdb.tables.columns.update(table.id, 'slug', {
  new_name: 'permalink',
});

await selfdb.tables.columns.remove(table.id, 'permalink');
```

### Data Operations

### TypeScript

```typescript
const tableId = await getTableId('posts');

const inserted = await selfdb.tables.data.insert(tableId, {
  id: crypto.randomUUID(),
  user_id: me.id,
  title: 'Hello SelfDB',
});

const updated = await selfdb.tables.data.updateRow(tableId, inserted.id as string, {
  published: true,
});

await selfdb.tables.data.deleteRow(tableId, inserted.id as string);
```

### Swift / iOS

```swift
let row = try await selfdb.tables.data.insert(table.id, data: [
  "title": AnyCodable("Hello SelfDB")
])

let updated = try await selfdb.tables.data.updateRow(
  table.id,
  rowId: row["id"]?.value as? String ?? "",
  updates: ["published": AnyCodable(true)]
)

try await selfdb.tables.data.deleteRow(table.id, rowId: row["id"]?.value as? String ?? "")
```

### Python

```python
await selfdb.tables.data.insert(table.id, {"id": "...", "title": "Hello SelfDB"})
await selfdb.tables.data.update_row(table.id, row_id, {"title": "Updated"})
await selfdb.tables.data.delete_row(table.id, row_id)
```

### Query Builder

```typescript
const result = await selfdb.tables.data
  .query(tableId)
  .search('hello')
  .sort('title', 'asc')
  .page(1)
  .pageSize(25)
  .execute();
```

## Storage

### Critical Rule: Upload Uses `bucketId`, Download Uses `bucketName`

That rule holds across the SDK variants even when method signatures differ.

```typescript
const bucketIdCache: Record<string, string> = {};

async function getBucketId(bucketName: string): Promise<string> {
  if (bucketIdCache[bucketName]) return bucketIdCache[bucketName];

  const buckets = await selfdb.storage.buckets.list({ search: bucketName, limit: 100 });
  const bucket = buckets.find((entry) => entry.name === bucketName);
  if (!bucket) throw new Error(`Bucket "${bucketName}" not found`);

  bucketIdCache[bucketName] = bucket.id;
  return bucket.id;
}

async function getBucketName(bucketId?: string): Promise<string | undefined> {
  if (!bucketId) return undefined;

  const cached = Object.entries(bucketIdCache).find(([, id]) => id === bucketId)?.[0];
  if (cached) return cached;

  const bucket = await selfdb.storage.buckets.get(bucketId);
  bucketIdCache[bucket.name] = bucket.id;
  return bucket.name;
}
```

### Bucket And File Operations

### TypeScript

```typescript
const bucket = await selfdb.storage.buckets.create({
  name: 'avatars',
  public: false,
});

const upload = await selfdb.storage.files.upload(bucket.id, {
  filename: 'avatar.png',
  data: new Uint8Array([1, 2, 3]),
  path: 'users/user-1/avatar.png',
  contentType: 'image/png',
});

const file = await selfdb.storage.files.get(upload.file_id);
const bucketName = file.bucket_name || (await getBucketName(file.bucket_id));

if (!bucketName || !file.path) throw new Error('Missing bucket or file path');

const bytes = await selfdb.storage.files.download({
  bucketName,
  path: file.path,
});
```

### Swift / iOS

```swift
let bucket = try await selfdb.storage.buckets.create(payload: BucketCreate(
  name: "avatars",
  public: false
))

let upload = try await selfdb.storage.files.upload(
  bucket.id,
  filename: "avatar.png",
  data: fileData
)

let bytes = try await selfdb.storage.files.download(
  bucketName: "avatars",
  path: "users/user-1/avatar.png"
)
```

### Python

```python
from selfdb.models import BucketCreate

bucket = await selfdb.storage.buckets.create(BucketCreate(
  name="avatars",
  public=False,
))

with open("avatar.png", "rb") as f:
  upload = await selfdb.storage.files.upload(bucket.id, "avatar.png", f)

bytes_ = await selfdb.storage.files.download("avatars", "users/user-1/avatar.png")
```

## Realtime

Login first in authenticated flows, then connect.

### TypeScript

```typescript
await selfdb.realtime.connect();

const channel = selfdb.realtime.channel('table:posts');

channel
  .on('INSERT', (payload) => console.log('insert', payload.new))
  .on('UPDATE', (payload) => console.log('update', payload.new, payload.old))
  .on('DELETE', (payload) => console.log('delete', payload.old));

await channel.subscribe();
```

### Swift / iOS

```swift
try await selfdb.realtime.connect()

let channel = selfdb.realtime.channel("table:posts")
  .on(.insert) { payload in print(payload.new) }
  .on(.update) { payload in print(payload.new) }
  .on(.delete) { payload in print(payload.old) }

try await channel.subscribe()
```

### Python

```python
await selfdb.realtime.connect()

channel = selfdb.realtime.channel("table:posts")
channel.on("INSERT", lambda p: print(p.new))
channel.on("UPDATE", lambda p: print(p.new))
channel.on("DELETE", lambda p: print(p.old))

await channel.subscribe()
```

If events are missing, make sure realtime is enabled on the table:

```typescript
const tableId = await getTableId('posts');
const table = await selfdb.tables.get(tableId);

if (!table.realtime_enabled) {
  await selfdb.tables.update(tableId, { realtime_enabled: true });
}
```

## Error Handling

### TypeScript

```typescript
import {
  SelfDBError,
  AuthenticationError,
  NotFoundError,
  PermissionDeniedError,
} from '@selfdb/js-sdk';

try {
  await selfdb.tables.get('missing-id');
} catch (error) {
  if (error instanceof NotFoundError) {
    console.log('Table not found');
  } else if (error instanceof AuthenticationError) {
    console.log('Login required');
  } else if (error instanceof PermissionDeniedError) {
    console.log('Access denied');
  } else if (error instanceof SelfDBError) {
    console.log(error.message, error.status);
  }
}
```

  ### Swift / iOS

  ```swift
  do {
    _ = try await selfdb.tables.get(tableId)
  } catch SelfDBError.notFound {
    print("Table not found")
  } catch SelfDBError.permissionDenied {
    print("Access denied")
  } catch {
    print(error)
  }
  ```

  ### Python

  ```python
  from selfdb.exceptions import SelfDBError, NotFoundError, PermissionDeniedError

  try:
    await selfdb.tables.get("missing-id")
  except NotFoundError:
    print("Table not found")
  except PermissionDeniedError:
    print("Access denied")
  except SelfDBError as error:
    print(error)
  ```

## Summary Rules

1. Do not create a custom users table.
2. Use `tableId` for row-level table data APIs.
3. Use `bucketId` for upload and `bucketName` plus `path` for download.
4. Enable realtime at the table level when needed.
5. Prefer SDK APIs over direct admin SQL for normal application work.
  6. Treat TypeScript, Swift, and Python SDKs as capability-parity clients with language-specific syntax differences.