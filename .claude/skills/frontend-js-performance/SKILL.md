---
name: frontend-js-performance
description: JS performance patterns — layout thrashing, index Maps, caching (functions, property access, Storage API), array iteration, early returns, RegExp hoisting, Set/Map lookups, immutable arrays, localStorage versioning. Use when writing loops, array sorting, repeated lookups, DOM reads/writes, RegExp, or localStorage/sessionStorage code in .ts/.tsx/.js/.jsx files.
---

# JavaScript Performance

Based on `react-best-practices` from `vercel-labs`.

## 1.1 Avoid Layout Thrashing

Don't interleave style writes with layout reads (`offsetWidth`, `getBoundingClientRect()`, `getComputedStyle()`)—forces synchronous reflows. Batch writes then read, or use CSS classes.

❌ Interleaved (2 forced reflows):
```ts
element.style.width = '100px'
const width = element.offsetWidth   // reflow
element.style.height = '200px'
const height = element.offsetHeight // reflow
```

✅ Batch writes, then read:
```ts
element.style.width = '100px'
element.style.height = '200px'
const { width, height } = element.getBoundingClientRect()
```

✅ Prefer CSS classes (cached by browser, better separation of concerns):
```tsx
<div className={isHighlighted ? 'highlighted-box' : ''}>Content</div>
```

Ref: [Layout-forcing properties gist](https://gist.github.com/paulirish/5d52fb081b3570c81e3a), [CSS Triggers](https://csstriggers.com/)

## 1.2 Index Maps for Repeated Lookups

Multiple `.find()` calls by same key → build a Map once (O(n)), then O(1) lookups.

❌ O(n) per lookup:
```ts
return orders.map(order => ({ ...order, user: users.find(u => u.id === order.userId) }))
```

✅ O(1) per lookup:
```ts
const userById = new Map(users.map(u => [u.id, u]))
return orders.map(order => ({ ...order, user: userById.get(order.userId) }))
```

## 1.3 Cache Property Access in Loops

```ts
const value = obj.config.settings.value
const len = arr.length
for (let i = 0; i < len; i++) { process(value) }
```

## 1.4 Cache Repeated Function Calls

Use a module-level Map to cache pure function results. Works everywhere (utilities, event handlers, not just components).

```ts
const slugifyCache = new Map<string, string>()

function cachedSlugify(text: string): string {
  if (slugifyCache.has(text)) return slugifyCache.get(text)!
  const result = slugify(text)
  slugifyCache.set(text, result)
  return result
}
```

For single-value caching with invalidation:
```ts
let isLoggedInCache: boolean | null = null

function isLoggedIn(): boolean {
  if (isLoggedInCache !== null) return isLoggedInCache
  isLoggedInCache = document.cookie.includes('auth=')
  return isLoggedInCache
}

function onAuthChange() { isLoggedInCache = null }
```

Ref: [vercel.com/blog/how-we-made-the-vercel-dashboard-twice-as-fast](https://vercel.com/blog/how-we-made-the-vercel-dashboard-twice-as-fast)

## 1.5 Cache Storage API Calls

`localStorage`, `sessionStorage`, `document.cookie` are synchronous and expensive. Cache reads in a module-level Map and keep in sync on writes.

```ts
const storageCache = new Map<string, string | null>()

function getLocalStorage(key: string) {
  if (!storageCache.has(key)) storageCache.set(key, localStorage.getItem(key))
  return storageCache.get(key)
}

function setLocalStorage(key: string, value: string) {
  localStorage.setItem(key, value)
  storageCache.set(key, value)
}
```

Cookie caching:
```ts
let cookieCache: Record<string, string> | null = null

function getCookie(name: string) {
  if (!cookieCache) {
    cookieCache = Object.fromEntries(document.cookie.split('; ').map(c => c.split('=')))
  }
  return cookieCache[name]
}
```

Invalidate on external changes:
```ts
window.addEventListener('storage', (e) => { if (e.key) storageCache.delete(e.key) })
document.addEventListener('visibilitychange', () => {
  if (document.visibilityState === 'visible') storageCache.clear()
})
```

## 1.6 Combine Multiple Array Iterations

❌ 3 iterations:
```ts
const admins = users.filter(u => u.isAdmin)
const testers = users.filter(u => u.isTester)
const inactive = users.filter(u => !u.isActive)
```

✅ 1 iteration:
```ts
const admins: User[] = [], testers: User[] = [], inactive: User[] = []
for (const user of users) {
  if (user.isAdmin) admins.push(user)
  if (user.isTester) testers.push(user)
  if (!user.isActive) inactive.push(user)
}
```

## 1.7 Early Length Check for Array Comparisons

Check lengths first (O(1)) before expensive comparisons—if lengths differ, arrays can't be equal.

```ts
function hasChanges(current: string[], original: string[]) {
  if (current.length !== original.length) return true
  const currentSorted = current.toSorted()
  const originalSorted = original.toSorted()
  for (let i = 0; i < currentSorted.length; i++) {
    if (currentSorted[i] !== originalSorted[i]) return true
  }
  return false
}
```

## 1.8 Early Return from Functions

Return immediately when result is determined to skip unnecessary processing.

❌ Continues checking all users after error found:
```ts
function validateUsers(users: User[]) {
  let hasError = false; let errorMessage = ''
  for (const user of users) {
    if (!user.email) { hasError = true; errorMessage = 'Email required' }
    if (!user.name) { hasError = true; errorMessage = 'Name required' }
  }
  return hasError ? { valid: false, error: errorMessage } : { valid: true }
}
```

✅ Returns on first error:
```ts
function validateUsers(users: User[]) {
  for (const user of users) {
    if (!user.email) return { valid: false, error: 'Email required' }
    if (!user.name) return { valid: false, error: 'Name required' }
  }
  return { valid: true }
}
```

## 1.9 Hoist RegExp Creation

Don't create RegExp inside render. Hoist static patterns to module scope; memoize dynamic patterns.

```tsx
const EMAIL_REGEX = /^[^\s@]+@[^\s@]+\.[^\s@]+$/

function Highlighter({ text, query }: Props) {
  const regex = useMemo(() => new RegExp(`(${escapeRegex(query)})`, 'gi'), [query])
  const parts = text.split(regex)
  return <>{parts.map((part, i) => ...)}</>
}
```

**Caution:** Global regex (`/g`) has mutable `lastIndex` state:
```ts
const regex = /foo/g
regex.test('foo')  // true, lastIndex = 3
regex.test('foo')  // false, lastIndex = 0
```

## 1.10 Loop for Min/Max Instead of Sort

Finding min/max requires O(n), not O(n log n) sort.

```ts
function getLatestProject(projects: Project[]) {
  if (projects.length === 0) return null
  let latest = projects[0]
  for (let i = 1; i < projects.length; i++) {
    if (projects[i].updatedAt > latest.updatedAt) latest = projects[i]
  }
  return latest
}

function getOldestAndNewest(projects: Project[]) {
  if (projects.length === 0) return { oldest: null, newest: null }
  let oldest = projects[0], newest = projects[0]
  for (let i = 1; i < projects.length; i++) {
    if (projects[i].updatedAt < oldest.updatedAt) oldest = projects[i]
    if (projects[i].updatedAt > newest.updatedAt) newest = projects[i]
  }
  return { oldest, newest }
}
```

## 1.11 Set/Map for O(1) Lookups

❌ O(n) per check:
```ts
const allowedIds = ['a', 'b', 'c']
items.filter(item => allowedIds.includes(item.id))
```
✅ O(1) per check:
```ts
const allowedIds = new Set(['a', 'b', 'c'])
items.filter(item => allowedIds.has(item.id))
```

## 1.12 toSorted() for Immutability

`.sort()` mutates in place — breaks React's immutability model (props/state should be read-only) and causes stale closure bugs in callbacks/effects. Use `.toSorted()`.

❌ Mutates props:
```ts
const sorted = useMemo(() => users.sort((a, b) => a.name.localeCompare(b.name)), [users])
```
✅ New array:
```ts
const sorted = useMemo(() => users.toSorted((a, b) => a.name.localeCompare(b.name)), [users])
```

Also: `.toReversed()`, `.toSpliced()`, `.with()` for immutable array operations.

## 1.13 Version and Minimize localStorage Data

Add version prefix to keys, store only needed fields, always wrap in try-catch (throws in incognito/quota exceeded).

```ts
const VERSION = 'v2'

function saveConfig(config: { theme: string; language: string }) {
  try { localStorage.setItem(`userConfig:${VERSION}`, JSON.stringify(config)) } catch {}
}

function loadConfig() {
  try {
    const data = localStorage.getItem(`userConfig:${VERSION}`)
    return data ? JSON.parse(data) : null
  } catch { return null }
}
```

Store minimal fields from server responses—prevents storing tokens/PII/internal flags.

Migration between versions:
```ts
function migrate() {
  try {
    const v1 = localStorage.getItem('userConfig:v1')
    if (v1) {
      const old = JSON.parse(v1)
      saveConfig({ theme: old.darkMode ? 'dark' : 'light', language: old.lang })
      localStorage.removeItem('userConfig:v1')
    }
  } catch {}
}
```
