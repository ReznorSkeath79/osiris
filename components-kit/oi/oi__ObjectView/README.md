# oi/ObjectView

- **Source:** [`src/components/oi/ObjectView.tsx`](../../../src/components/oi/ObjectView.tsx) (584 lines, client component)
- **Category:** oi · **Replication effort:** M
- **Exports:** `ObjectView`
- **npm deps:** `react`, `lucide-react`
- **Internal imports:** `@/lib/oi/forecast`, `@/lib/oi/objects`, `@/lib/oi/research`, `@/lib/oi/state`, `@/lib/oi/types`, `./theme`, `./atoms`, `./lists`, `./quotes`, `@/lib/oi/sources`, `@/lib/oi/quant`
- **API routes called:** none
- **globals.css classes:** `.oi-btn`, `.styled-scrollbar`
- **Keyframes:** none


## Props

```ts
export interface ObjectViewProps {
  s: RunState;
  sel: Selection;
  onSelect: (key: string | null) => void;
  onLocate: (lat: number, lng: number, zoom?: number) => void;
  onAsk: (actorId: string) => void;
  /** Open the selection in the graph view, where the workspace has one. */
  onGraph?: () => void;
  /** 'panel' fills a workspace column; 'card' sits inline in the docked panel. */
  variant?: 'panel' | 'card';
  /** Back to whatever the column showed before (the workspace's lists). */
  onBack?: () => void;
}
```

## Styles

The exact rules this component relies on are in [`styles.css`](styles.css).

## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Bring `styles.css` (or port it to Tailwind)
- [ ] Install: `npm i react lucide-react`
- [ ] No API dependency
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
