---
name: frontend-async-waterfalls
description: Async waterfall avoidance — deferred await, Promise.all, Suspense boundaries, React 19 use() with promise caching. Use when writing async/await, Promise chains, data-fetching, Suspense, or use() in .ts/.tsx/.js/.jsx files.
---

# Async Waterfall Avoidance

Based on `react-best-practices` from `vercel-labs`.

## 1.1 Defer Await Until Needed

Move `await` into branches where actually used to avoid blocking paths that don't need the result.

❌ Blocks both branches:
```ts
async function handleRequest(userId: string, skipProcessing: boolean) {
  const userData = await fetchUserData(userId)
  if (skipProcessing) return { skipped: true }
  return processUserData(userData)
}
```

✅ Only blocks when needed:
```ts
async function handleRequest(userId: string, skipProcessing: boolean) {
  if (skipProcessing) return { skipped: true }
  const userData = await fetchUserData(userId)
  return processUserData(userData)
}
```

Same principle applies to early-return checks: defer fetches until after validation guards that don't need the data.

## 1.2 Dependency-Based Parallelization

Maximize parallelism for operations with partial dependencies.

❌ `profile` waits for `config` unnecessarily:
```ts
const [user, config] = await Promise.all([fetchUser(), fetchConfig()])
const profile = await fetchProfile(user.id)
```

✅ `config` and `profile` run in parallel:
```ts
const userPromise = fetchUser()
const profilePromise = userPromise.then(user => fetchProfile(user.id))
const [user, config, profile] = await Promise.all([userPromise, fetchConfig(), profilePromise])
```

Alternatively, create all promises first and `Promise.all()` at the end.

## 1.3 Prevent Waterfall Chains in Server-Side Functions

In Server Functions and server-side logic, start independent operations immediately, even if you don't await them yet.

❌ Sequential:
```ts
async function loadDashboard(userId: string) {
  const session = await auth()
  const config = await fetchConfig()
  const data = await fetchData(session.user.id)
  return { data, config }
}
```

✅ Parallel start:
```ts
async function loadDashboard(userId: string) {
  const sessionPromise = auth()
  const configPromise = fetchConfig()
  const session = await sessionPromise
  const [config, data] = await Promise.all([configPromise, fetchData(session.user.id)])
  return { data, config }
}
```

## 1.4 Promise.all() for Independent Operations

When async operations have no interdependencies, execute concurrently.

❌ Sequential (3 round trips):
```ts
const user = await fetchUser()
const posts = await fetchPosts()
const comments = await fetchComments()
```

✅ Parallel (1 round trip):
```ts
const [user, posts, comments] = await Promise.all([fetchUser(), fetchPosts(), fetchComments()])
```

## 1.5 Strategic Suspense Boundaries

Use Suspense boundaries so wrapper UI renders immediately while data loads.

❌ Entire page blocked by data:
```tsx
async function Page() {
  const data = await fetchData()
  return (
    <div>
      <div>Sidebar</div>
      <DataDisplay data={data} />
      <div>Footer</div>
    </div>
  )
}
```

✅ Data streams in independently:
```tsx
function Page() {
  return (
    <div>
      <div>Sidebar</div>
      <Suspense fallback={<Skeleton />}>
        <DataDisplay />
      </Suspense>
      <div>Footer</div>
    </div>
  )
}

async function DataDisplay() {
  const data = await fetchData()
  return <div>{data.content}</div>
}
```

Share promises across components via props + React 19's `use()`:
```tsx
function Page() {
  const dataPromise = fetchData()
  return (
    <Suspense fallback={<Skeleton />}>
      <DataDisplay dataPromise={dataPromise} />
      <DataSummary dataPromise={dataPromise} />
    </Suspense>
  )
}

function DataDisplay({ dataPromise }: { dataPromise: Promise<Data> }) {
  const data = use(dataPromise)
  return <div>{data.content}</div>
}

function DataSummary({ dataPromise }: { dataPromise: Promise<Data> }) {
  const data = use(dataPromise)
  return <div>{data.summary}</div>
}
```

**Skip this pattern** for: critical layout data (affects positioning), small fast queries, or when layout shift is unacceptable. Trade-off: faster initial paint vs potential layout shift.

## 1.6 Promise Caching and the `use` API

React 19's `use` + module-level promise cache enables request deduplication without external libraries.

❌ Each instance fetches separately:
```tsx
function UserList() {
  const [users, setUsers] = useState([])
  useEffect(() => { fetch('/api/users').then(r => r.json()).then(setUsers) }, [])
}
```

✅ Shared via module-level cache:
```tsx
import { use } from 'react'

const requestCache = new Map<string, Promise<any>>()

function getSharedData(url: string) {
  if (!requestCache.has(url)) requestCache.set(url, fetch(url).then(r => r.json()))
  return requestCache.get(url)!
}

function UserList() {
  const users = use(getSharedData('/api/users'))
  return <ul>{users.map(u => <li key={u.id}>{u.name}</li>)}</ul>
}
```

The module-level Map stores the Promise indefinitely — once fetched, any component mounting later instantly resolves the cached Promise (implicit "cache forever" for immutable data). Clear the cache explicitly for mutations.

For mutations, use React 19's `useTransition` with async functions:
```tsx
const [isPending, startTransition] = useTransition()
const trigger = () => {
  startTransition(async () => {
    await updateUser('/api/user')
    // Clear cache Map here to trigger re-fetches
  })
}
```

Ref: [react.dev/reference/react/use](https://react.dev/reference/react/use)
