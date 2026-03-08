---
name: frontend-server-components
description: React Server Components and Server Functions — auth, RSC serialization, React.cache(), cross-request caching, parallel data fetching, detached promises. Use when writing RSC, Server Functions ('use server'), or RSC-to-client prop boundaries in .ts/.tsx/.js/.jsx files.
---

# Server-Side Performance

Based on `react-best-practices` from `vercel-labs`.

## 1.1 Authenticate Server Functions

Server Functions (`'use server'`) are exposed as public endpoints that can be invoked directly. Always verify auth+authz **inside** each function—don't rely solely on middleware or component-level checks. Treat them with the same security considerations as public-facing API endpoints.

❌ No auth:
```ts
'use server'
export async function deleteUser(userId: string) {
  await db.user.delete({ where: { id: userId } })
}
```

✅ Auth + authz + input validation:
```ts
'use server'
import { verifySession } from './lib/auth'
import { z } from 'zod'

const schema = z.object({ userId: z.string().uuid(), name: z.string().min(1).max(100), email: z.string().email() })

export async function updateProfile(data: unknown) {
  const validated = schema.parse(data)
  const session = await verifySession()
  if (!session) throw new Error('Unauthorized')
  if (session.user.id !== validated.userId) throw new Error('Can only update own profile')
  await db.user.update({ where: { id: validated.userId }, data: { name: validated.name, email: validated.email } })
  return { success: true }
}
```

## 1.2 Avoid Duplicate Serialization in RSC Props

RSC→client serialization deduplicates by object reference, not value. Transformations (`.toSorted()`, `.filter()`, `.map()`) create new references → duplicated data. Do transformations in client.

❌ Sends 6 strings (2 arrays × 3):
```tsx
<ClientList usernames={usernames} usernamesOrdered={usernames.toSorted()} />
```

✅ Sends 3 strings, transform client-side:
```tsx
<ClientList usernames={usernames} />
// Client: const sorted = useMemo(() => [...usernames].sort(), [usernames])
```

Impact by type:
- `string[]`/`number[]`/`boolean[]`: **HIGH** — array + all primitives duplicated
- `object[]`: **LOW** — array duplicated, nested objects deduplicated by reference

Deduplication works recursively. Operations breaking it (create new references): `.toSorted()`, `.filter()`, `.map()`, `.slice()`, `[...arr]`, `{...obj}`, `Object.assign()`, `structuredClone()`, `JSON.parse(JSON.stringify())`.

More bad patterns:
```tsx
// ❌ Passes filtered subset alongside original
<C users={users} active={users.filter(u => u.active)} />
// ❌ Passes destructured field alongside full object
<C product={product} productName={product.name} />
// ✅ Pass source only, derive/destructure in client
<C users={users} />
<C product={product} />
```

**Exception:** Pass derived data when transformation is expensive or client doesn't need original.

## 1.3 Cross-Request LRU Caching

`React.cache()` only works within one request. For data shared across sequential requests, use an LRU cache:

```ts
import { LRUCache } from 'lru-cache'

const cache = new LRUCache<string, any>({ max: 1000, ttl: 5 * 60 * 1000 })

export async function getUser(id: string) {
  const cached = cache.get(id)
  if (cached) return cached
  const user = await db.user.findUnique({ where: { id } })
  cache.set(id, user)
  return user
}
```

Use when sequential user actions hit multiple endpoints needing the same data within seconds. In serverless, each invocation runs in isolation — consider Redis for cross-process caching. Ref: [github.com/isaacs/node-lru-cache](https://github.com/isaacs/node-lru-cache)

## 1.4 Hoist Static I/O to Module Level

Module-level code runs once on first import, not per request. Hoist static asset loading (fonts, logos, config files, templates) to module level to eliminate redundant reads.

**Don't use** for: per-request/per-user assets, runtime-changing files, large files that consume too much memory, or sensitive data. In serverless, cold starts re-execute module-level code but warm invocations reuse it.

## 1.5 Minimize Serialization at RSC Boundaries

RSC serializes all object props into strings embedded in the HTML response and subsequent RSC requests. Only pass fields the client uses.

❌ Serializes all 50 fields:
```tsx
async function Page() {
  const user = await fetchUser()
  return <Profile user={user} />
}
```

✅ Serializes only what's needed:
```tsx
async function Page() {
  const user = await fetchUser()
  return <Profile name={user.name} />
}

'use client'
function Profile({ name }: { name: string }) {
  return <div>{name}</div>
}
```

## 1.6 Parallel Data Fetching with Component Composition

RSCs execute sequentially within a tree. Split data-fetching into sibling components so they fetch in parallel.

❌ Sidebar waits for Page's fetch:
```tsx
export default async function Page() {
  const header = await fetchHeader()
  return <div><div>{header}</div><Sidebar /></div>
}
```

✅ Both fetch simultaneously:
```tsx
async function Header() {
  const data = await fetchHeader()
  return <div>{data}</div>
}
async function Sidebar() {
  const items = await fetchSidebarItems()
  return <nav>{items.map(renderItem)}</nav>
}
export default function Page() {
  return <div><Header /><Sidebar /></div>
}
```

Alternative: use `children` prop to break sequential execution chains:
```tsx
function Layout({ children }: { children: ReactNode }) {
  return <div><Header />{children}</div>
}
export default function Page() {
  return <Layout><Sidebar /></Layout>
}
```

## 1.7 Per-Request Deduplication with React.cache()

```ts
import { cache } from 'react'

export const getCurrentUser = cache(async () => {
  const session = await auth()
  if (!session?.user?.id) return null
  return await db.user.findUnique({ where: { id: session.user.id } })
})
```

Multiple calls within one request execute the query only once. `React.cache()` uses `Object.is` for cache keys — avoid inline objects as arguments:

```ts
// ❌ Always cache miss — new object each call
getUser({ uid: 1 })
getUser({ uid: 1 })  // Cache miss, runs query again

// ✅ Cache hit — same reference
const params = { uid: 1 }
getUser(params)  // Query runs
getUser(params)  // Cache hit
```

If you must pass objects, pass the same reference. Primitives always work.

Ref: [react.dev/reference/react/cache](https://react.dev/reference/react/cache)

## 1.8 Detached Promises for Non-Blocking Operations

Don't await logging/analytics/notifications that shouldn't block the response.

❌ Blocks response:
```ts
'use server'
export async function submitOrder(data: OrderData) {
  await updateDatabase(data)
  await logUserAction({ action: 'order_submitted', orderId: data.id })
  return { status: 'success' }
}
```

✅ Non-blocking:
```ts
'use server'
export async function submitOrder(data: OrderData) {
  await updateDatabase(data)
  logUserAction({ action: 'order_submitted', orderId: data.id }).catch(console.error)
  return { status: 'success' }
}
```

Use for: analytics, audit logging, notifications, cache invalidation, cleanup tasks.
