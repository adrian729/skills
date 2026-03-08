---
name: frontend-bundle-size
description: Bundle size optimization — barrel import avoidance, dynamic import(), React.lazy, preloading on user intent. Use when adding external package imports, npm dependencies, lazy-loading, or preloading heavy components in .ts/.tsx/.js/.jsx files.
---

# Bundle Size Optimization

Based on `react-best-practices` from `vercel-labs`.

## 1.1 Avoid Barrel File Imports

Import directly from source files instead of barrel files (`index.js` re-exports) to avoid loading unused modules.

❌ Imports entire library:
```tsx
import { Check, X, Menu } from 'lucide-react'       // 1,583 modules, ~2.8s
import { Button, TextField } from '@mui/material'     // 2,225 modules, ~4.2s
```

✅ Direct imports:
```tsx
import Check from 'lucide-react/dist/esm/icons/check'
import Button from '@mui/material/Button'
```

Direct imports provide faster dev boot, builds, cold starts, and HMR.

Commonly affected: `lucide-react`, `@mui/material`, `@mui/icons-material`, `@tabler/icons-react`, `react-icons`, `@headlessui/react`, `@radix-ui/react-*`, `lodash`, `ramda`, `date-fns`, `rxjs`, `react-use`.

Ref: [vercel.com/blog/how-we-optimized-package-imports-in-next-js](https://vercel.com/blog/how-we-optimized-package-imports-in-next-js)

## 1.2 Conditional Module Loading

Load large data/modules only when a feature is activated via dynamic `import()` inside `useEffect`.

```tsx
function AnimationPlayer({ enabled, setEnabled }: { enabled: boolean; setEnabled: React.Dispatch<React.SetStateAction<boolean>> }) {
  const [frames, setFrames] = useState<Frame[] | null>(null)

  useEffect(() => {
    if (enabled && !frames && typeof window !== 'undefined') {
      import('./animation-frames.js')
        .then(mod => setFrames(mod.frames))
        .catch(() => setEnabled(false))
    }
  }, [enabled, frames, setEnabled])

  if (!frames) return <Skeleton />
  return <Canvas frames={frames} />
}
```

The `typeof window !== 'undefined'` check prevents bundling for SSR.

## 1.3 Defer Non-Critical Third-Party Libraries

Analytics, logging, and error tracking don't block interaction. Load after hydration using `React.lazy` + `Suspense` + a client-side guard (`useEffect` to set `isClient`).

```tsx
const Analytics = lazy(() =>
  import('./analytics').then(m => ({ default: m.Analytics }))
)

export default function RootLayout({ children }) {
  const [isClient, setIsClient] = useState(false)
  useEffect(() => { setIsClient(true) }, [])

  return (
    <html><body>
      {children}
      {isClient && <Suspense fallback={null}><Analytics /></Suspense>}
    </body></html>
  )
}
```

## 1.4 Dynamic Imports for Heavy Components

Use `React.lazy` + `Suspense` to lazy-load large components not needed on initial render.

```tsx
const MonacoEditor = lazy(() =>
  import('./monaco-editor').then(m => ({ default: m.MonacoEditor }))
)

function CodePanel({ code }: { code: string }) {
  return (
    <Suspense fallback={<div>Loading Editor...</div>}>
      <MonacoEditor value={code} />
    </Suspense>
  )
}
```

## 1.5 Preload Based on User Intent

Preload heavy bundles before they're needed (on hover/focus or when a feature flag enables).

```tsx
function EditorButton({ onClick }: { onClick: () => void }) {
  const preload = () => { if (typeof window !== 'undefined') void import('./monaco-editor') }
  return <button onMouseEnter={preload} onFocus={preload} onClick={onClick}>Open Editor</button>
}
```

Preload when a feature flag is enabled (state-driven rather than interaction-driven):
```tsx
function FlagsProvider({ children, flags }: Props) {
  useEffect(() => {
    if (flags.editorEnabled && typeof window !== 'undefined') {
      void import('./monaco-editor').then(mod => mod.init())
    }
  }, [flags.editorEnabled])

  return <FlagsContext.Provider value={flags}>{children}</FlagsContext.Provider>
}
```
