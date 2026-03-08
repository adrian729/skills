---
name: frontend-rendering-dom
description: Rendering and DOM performance — SVG animation wrappers, CSS content-visibility, static JSX hoisting, hydration, Activity, conditional rendering, useTransition, event listener deduplication, passive listeners. Use when working on animations, SVG, CSS performance, hydration, conditional rendering, show/hide toggling, event listeners, or loading-state UIs in .ts/.tsx/.js/.jsx/.css files.
---

# Rendering and DOM Performance

Based on `react-best-practices` from `vercel-labs`.

## 1.1 Animate SVG Wrapper Instead of SVG Element

Many browsers lack hardware acceleration for CSS animations on SVG elements. Wrap SVG in a `<div>` and animate the wrapper for GPU acceleration. Applies to all CSS transforms and transitions (`transform`, `opacity`, `translate`, `scale`, `rotate`).

```tsx
// ❌ <svg className="animate-spin">...</svg>
// ✅
<div className="animate-spin"><svg>...</svg></div>
```

## 1.2 CSS content-visibility for Long Lists

Apply `content-visibility: auto` with `contain-intrinsic-size` to defer off-screen rendering. For 1000 items, browser skips layout/paint for ~990 off-screen items.

```css
.message-item {
  content-visibility: auto;
  contain-intrinsic-size: 0 80px;
}
```

## 1.3 Hoist Static JSX Elements

Extract static JSX outside components to module scope to avoid re-creation each render.

```tsx
const loadingSkeleton = <div className="animate-pulse h-20 bg-gray-200" />

function Container() {
  return <div>{loading && loadingSkeleton}</div>
}
```

## 1.4 Optimize SVG Precision

Reduce SVG coordinate precision to decrease file size.

```svg
<!-- ❌ --> <path d="M 10.293847 20.847362 L 30.938472 40.192837" />
<!-- ✅ --> <path d="M 10.3 20.8 L 30.9 40.2" />
```

## 1.5 Prevent Hydration Mismatch Without Flickering

For client-storage-dependent content (theme, preferences, auth states), inject a synchronous inline script that updates the DOM before React hydrates. Two common alternatives both fail:
- Direct `localStorage` access during render → breaks SSR (`localStorage` undefined on server)
- `useState` + `useEffect` → visible flash of default value after hydration

✅ No flicker, no hydration mismatch:
```tsx
function ThemeWrapper({ children }: { children: ReactNode }) {
  return (
    <>
      <div id="theme-wrapper">{children}</div>
      <script dangerouslySetInnerHTML={{ __html: `
        (function() {
          try {
            var theme = localStorage.getItem('theme') || 'light';
            var el = document.getElementById('theme-wrapper');
            if (el) el.className = theme;
          } catch (e) {}
        })();
      `}} />
    </>
  )
}
```

## 1.6 Suppress Expected Hydration Mismatches

For intentionally different server/client values (random IDs, dates, locale/timezone formatting), use `suppressHydrationWarning`. Don't use it to hide real bugs or overuse it.

```tsx
<span suppressHydrationWarning>{new Date().toLocaleString()}</span>
```

## 1.7 Activity Component for Show/Hide

Use React's `<Activity>` to preserve state/DOM for expensive components that toggle visibility. Avoids expensive re-renders and state loss.

```tsx
import { Activity } from 'react'

function Dropdown({ isOpen }: Props) {
  return (
    <Activity mode={isOpen ? 'visible' : 'hidden'}>
      <ExpensiveMenu />
    </Activity>
  )
}
```

## 1.8 Boolean Conversion for Conditional Rendering

Use `!!` or `Boolean()` with `&&` to prevent rendering falsy values like `0` or `NaN`.

❌ Renders "0" when count is 0:
```tsx
{count && <span className="badge">{count}</span>}
```
✅ Renders nothing when count is 0:
```tsx
{!!count && <span className="badge">{count}</span>}
```

## 1.9 useTransition Over Manual Loading States

Use `useTransition` instead of manual `useState` for loading states. Benefits: built-in `isPending` (no manual `setIsLoading`), pending state resets even if transition throws, keeps UI responsive, new transitions automatically cancel pending ones.

❌ Manual loading:
```tsx
const [isLoading, setIsLoading] = useState(false)
const handleSearch = async (value: string) => {
  setIsLoading(true); setQuery(value)
  const data = await fetchResults(value)
  setResults(data); setIsLoading(false)
}
```

✅ useTransition:
```tsx
const [isPending, startTransition] = useTransition()
const handleSearch = (value: string) => {
  setQuery(value)
  startTransition(async () => { setResults(await fetchResults(value)) })
}
```

Ref: [react.dev/reference/react/useTransition](https://react.dev/reference/react/useTransition)

## 1.10 Deduplicate Global Event Listeners

Use module-level state to share one global listener across all component instances.

❌ N instances = N listeners:
```ts
function useKeyboardShortcut(key: string, callback: () => void) {
  useEffect(() => {
    const handler = (e: KeyboardEvent) => { if (e.metaKey && e.key === key) callback() }
    window.addEventListener('keydown', handler)
    return () => window.removeEventListener('keydown', handler)
  }, [key, callback])
}
```

✅ N instances = 1 listener via module-level Map + single global handler:
```tsx
const keyCallbacks = new Map<string, Set<() => void>>()
let isListenerAttached = false

const globalHandler = (e: KeyboardEvent) => {
  if (e.metaKey && keyCallbacks.has(e.key)) keyCallbacks.get(e.key)!.forEach(cb => cb())
}

function useKeyboardShortcut(key: string, callback: () => void) {
  useEffect(() => {
    if (!keyCallbacks.has(key)) keyCallbacks.set(key, new Set())
    keyCallbacks.get(key)!.add(callback)
    if (!isListenerAttached) {
      window.addEventListener('keydown', globalHandler)
      isListenerAttached = true
    }
    return () => {
      const set = keyCallbacks.get(key)
      if (set) { set.delete(callback); if (set.size === 0) keyCallbacks.delete(key) }
      if (keyCallbacks.size === 0 && isListenerAttached) {
        window.removeEventListener('keydown', globalHandler)
        isListenerAttached = false
      }
    }
  }, [key, callback])
}
```

## 1.11 Passive Event Listeners for Scrolling

Add `{ passive: true }` to touch/wheel listeners to enable immediate scrolling. Browsers wait for listeners to check `preventDefault()`—passive tells them not to.

```ts
useEffect(() => {
  const handleTouch = (e: TouchEvent) => console.log(e.touches[0].clientX)
  const handleWheel = (e: WheelEvent) => console.log(e.deltaY)

  document.addEventListener('touchstart', handleTouch, { passive: true })
  document.addEventListener('wheel', handleWheel, { passive: true })

  return () => {
    document.removeEventListener('touchstart', handleTouch)
    document.removeEventListener('wheel', handleWheel)
  }
}, [])
```

**Use** for tracking/analytics, any listener not calling `preventDefault()`. **Don't use** for custom gestures/zoom or any listener needing `preventDefault()`.
