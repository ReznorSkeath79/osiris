# LiveAlerts

- **Source:** [`src/components/LiveAlerts.tsx`](../../../src/components/LiveAlerts.tsx) (1227 lines, client component)
- **Category:** panels · **Replication effort:** L
- **Exports:** `toWarning`, `urgency`, `expiryLabel`, `LiveAlerts`
- **npm deps:** `react`, `react-dom`, `framer-motion`, `lucide-react`
- **Internal imports:** `./AiOverview`, `@/lib/alert-digest`
- **API routes called:** none
- **globals.css classes:** `.animate-osiris-pulse`, `.glass-panel`, `.gotham-tag`, `.gotham-tag--high`, `.hud-text`, `.styled-scrollbar`
- **Keyframes:** `osiris-pulse`


## Props

```ts
interface LiveAlertsProps {
  data: LiveAlertsData;
  onLocate: (lat: number, lng: number, options?: LocateOptions) => void;
  /** Whether the reports being shown are pinned on the map, and the switch for it. */
  pinsOn?: boolean;
  onTogglePins?: (on: boolean) => void;
  /** The pinned reports the filters currently leave showing, so the map can follow. */
  onPinnedChange?: (ids: string[]) => void;
  onWatchFeed?: (url: string, name: string) => void;
  /** Re-pull /api/news. */
  onRefresh?: () => Promise<unknown> | void;
}
```

## Styles

The exact rules this component relies on are in [`styles.css`](styles.css).

## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Bring `styles.css` (or port it to Tailwind)
- [ ] Install: `npm i react react-dom framer-motion lucide-react`
- [ ] No API dependency
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
