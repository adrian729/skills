---
name: frontend-rerender-optimization
description: React re-render optimization — derived state, memo/useCallback discipline, stable defaults, narrow effect deps, functional setState, lazy init, useRef, startTransition. Use when writing React components or hooks with useState, useEffect, useMemo, useCallback, useRef, or memo() in .ts/.tsx/.js/.jsx files.
---

# Re-render Optimization

Based on `react-best-practices` from `vercel-labs`.

## 1.1 Derive State During Rendering

If a value can be computed from current props/state, derive it during render—don't store in state or update via effect.

❌ Redundant state + effect:
```tsx
const [firstName, setFirstName] = useState('First')
const [lastName, setLastName] = useState('Last')
const [fullName, setFullName] = useState('')
useEffect(() => { setFullName(firstName + ' ' + lastName) }, [firstName, lastName])
```

✅ Derive directly:
```tsx
const [firstName, setFirstName] = useState('First')
const [lastName, setLastName] = useState('Last')
const fullName = firstName + ' ' + lastName
```

Ref: [react.dev/learn/you-might-not-need-an-effect](https://react.dev/learn/you-might-not-need-an-effect)

## 1.2 Defer State Reads to Usage Point

Don't subscribe to dynamic state (searchParams, localStorage) if you only read it inside callbacks.

❌ Re-renders on every searchParams change:
```tsx
function ShareButton({ chatId }: { chatId: string }) {
  const searchParams = useSearchParams()
  const handleShare = () => { shareChat(chatId, { ref: searchParams.get('ref') }) }
  return <button onClick={handleShare}>Share</button>
}
```

✅ Read on demand:
```tsx
function ShareButton({ chatId }: { chatId: string }) {
  const handleShare = () => {
    const ref = new URLSearchParams(window.location.search).get('ref')
    shareChat(chatId, { ref })
  }
  return <button onClick={handleShare}>Share</button>
}
```

## 1.3 Don't useMemo Simple Primitive Expressions

Simple expressions with primitive results (boolean, number, string) cost less than `useMemo` + dependency comparison.

❌
```tsx
const isLoading = useMemo(() => user.isLoading || notifications.isLoading, [user.isLoading, notifications.isLoading])
```
✅
```tsx
const isLoading = user.isLoading || notifications.isLoading
```

## 1.4 Stable Defaults for Memoized Component Props

When a `memo()`'d component has non-primitive optional props with defaults, inline defaults break memoization (new reference each render). Extract to a constant.

❌ `onClick` differs every render:
```tsx
const UserAvatar = memo(function UserAvatar({ onClick = () => {} }: { onClick?: () => void }) { /* ... */ })
```

✅ Stable default:
```tsx
const NOOP = () => {};
const UserAvatar = memo(function UserAvatar({ onClick = NOOP }: { onClick?: () => void }) { /* ... */ })
```

## 1.5 Extract to Memoized Components

Extract expensive work into `memo()`'d components so early returns skip the computation.

❌ Computes avatar even when loading:
```tsx
function Profile({ user, loading }: Props) {
  const avatar = useMemo(() => { const id = computeAvatarId(user); return <Avatar id={id} /> }, [user])
  if (loading) return <Skeleton />
  return <div>{avatar}</div>
}
```

✅ Skips computation when loading:
```tsx
const UserAvatar = memo(function UserAvatar({ user }: { user: User }) {
  const id = useMemo(() => computeAvatarId(user), [user])
  return <Avatar id={id} />
})

function Profile({ user, loading }: Props) {
  if (loading) return <Skeleton />
  return <div><UserAvatar user={user} /></div>
}
```

## 1.6 Narrow Effect Dependencies

Use primitive dependencies instead of objects. Compute derived booleans outside the effect.

❌ Re-runs on any user field change:
```tsx
useEffect(() => { console.log(user.id) }, [user])
```
✅ Re-runs only when id changes:
```tsx
useEffect(() => { console.log(user.id) }, [user.id])
```

For continuous values, derive a boolean first:
```tsx
const isMobile = width < 768
useEffect(() => { if (isMobile) enableMobileMode() }, [isMobile])
```

## 1.7 Put Interaction Logic in Event Handlers

If a side effect is triggered by a specific user action, run it in the event handler. Don't model actions as state + effect.

❌ Event modeled as state + effect (re-runs on `theme` change, can duplicate):
```tsx
const [submitted, setSubmitted] = useState(false)
useEffect(() => { if (submitted) { post('/api/register'); showToast('Registered', theme) } }, [submitted, theme])
```

✅ Direct in handler:
```tsx
function handleSubmit() { post('/api/register'); showToast('Registered', theme) }
```

Ref: [react.dev/learn/removing-effect-dependencies](https://react.dev/learn/removing-effect-dependencies#should-this-code-move-to-an-event-handler)

## 1.8 Subscribe to Derived State

Subscribe to derived booleans instead of continuous values to reduce re-render frequency.

❌ Re-renders on every pixel:
```tsx
const width = useWindowWidth()
const isMobile = width < 768
```

✅ Re-renders only on boolean transition:
```tsx
const isMobile = useMediaQuery('(max-width: 767px)')
```

## 1.9 Functional setState Updates

Use functional form when updating state based on current value. Prevents stale closures and eliminates state dependencies in callbacks.

❌ Stale closure risk, recreates on every `items` change:
```tsx
// Recreated every time items changes → child re-renders unnecessarily
const addItems = useCallback((newItems: Item[]) => { setItems([...items, ...newItems]) }, [items])
// Missing items dependency → always references initial items (stale closure bug)
const removeItem = useCallback((id: string) => { setItems(items.filter(item => item.id !== id)) }, [])
```

✅ Stable callback, always latest state:
```tsx
const addItems = useCallback((newItems: Item[]) => { setItems(curr => [...curr, ...newItems]) }, [])
const removeItem = useCallback((id: string) => { setItems(curr => curr.filter(item => item.id !== id)) }, [])
```

Use functional updates when: state depends on previous value, inside `useCallback`/`useMemo`, event handlers referencing state, or async operations updating state. Direct updates are fine for static values, values from props/arguments, or when state doesn't depend on previous value.

## 1.10 Lazy State Initialization

Pass a function to `useState` for expensive initial values. Without function form, the initializer runs on every render.

❌ `buildSearchIndex()` runs every render:
```tsx
const [searchIndex, setSearchIndex] = useState(buildSearchIndex(items))
```

✅ Runs only once:
```tsx
const [searchIndex, setSearchIndex] = useState(() => buildSearchIndex(items))
```

Also works for localStorage:
```tsx
const [settings, setSettings] = useState(() => {
  const stored = localStorage.getItem('settings')
  return stored ? JSON.parse(stored) : {}
})
```

Use for: localStorage/sessionStorage reads, building data structures, DOM reads, heavy transformations. Unnecessary for simple primitives (`useState(0)`), direct references (`useState(props.value)`), or cheap literals (`useState({})`).

## 1.11 Transitions for Non-Urgent Updates

Mark frequent non-urgent state updates as transitions via `startTransition` to maintain UI responsiveness.

```tsx
import { startTransition } from 'react'

useEffect(() => {
  const handler = () => { startTransition(() => setScrollY(window.scrollY)) }
  window.addEventListener('scroll', handler, { passive: true })
  return () => window.removeEventListener('scroll', handler)
}, [])
```

## 1.12 useRef for Transient Values

Values that change frequently but don't need re-renders (mouse position, intervals, transient flags) → `useRef`. Updating a ref does not trigger a re-render. Keep component state for UI; use refs for temporary DOM-adjacent values.

❌ Re-renders every mousemove:
```tsx
const [lastX, setLastX] = useState(0)
useEffect(() => {
  const onMove = (e: MouseEvent) => setLastX(e.clientX)
  window.addEventListener('mousemove', onMove)
  return () => window.removeEventListener('mousemove', onMove)
}, [])
```

✅ No re-renders:
```tsx
const lastXRef = useRef(0)
const dotRef = useRef<HTMLDivElement>(null)
useEffect(() => {
  const onMove = (e: MouseEvent) => {
    lastXRef.current = e.clientX
    if (dotRef.current) dotRef.current.style.transform = `translateX(${e.clientX}px)`
  }
  window.addEventListener('mousemove', onMove)
  return () => window.removeEventListener('mousemove', onMove)
}, [])
```
