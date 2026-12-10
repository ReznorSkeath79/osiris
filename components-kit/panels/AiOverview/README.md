# AiOverview

- **Source:** [`src/components/AiOverview.tsx`](../../../src/components/AiOverview.tsx) (293 lines, client component)
- **Category:** panels · **Replication effort:** M
- **Exports:** `AiOverview`
- **npm deps:** `react`, `framer-motion`, `lucide-react`
- **Internal imports:** `@/lib/alert-digest`
- **API routes called:** `/api/ai/overview`
- **globals.css classes:** `.animate-osiris-pulse`
- **Keyframes:** `osiris-pulse`


## Props

```ts
interface AiOverviewProps {
  mode: 'alerts' | 'markets';
  payload: unknown;
  accent?: string;
  /** Changes when the underlying feed changes, so a stale read-out can say so. */
  signature?: string;
  activeThreadId?: string | null;
  onThreadSelect?: (id: string | null) => void;
  onOpenChange?: (open: boolean) => void;
}
```

## Styles

The exact rules this component relies on are in [`styles.css`](styles.css).

## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Bring `styles.css` (or port it to Tailwind)
- [ ] Install: `npm i react framer-motion lucide-react`
- [ ] Stub or reimplement the API routes above (see `src/app/api/`)
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
