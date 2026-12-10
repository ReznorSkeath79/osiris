# IntelFeed

- **Source:** [`src/components/IntelFeed.tsx`](../../../src/components/IntelFeed.tsx) (176 lines, client component)
- **Category:** panels · **Replication effort:** M
- **Exports:** `IntelFeed`
- **npm deps:** `react`, `framer-motion`, `lucide-react`
- **Internal imports:** none
- **API routes called:** none
- **globals.css classes:** `.animate-osiris-pulse`, `.glass-panel`, `.gotham-tag`, `.gotham-tag--critical`, `.gotham-tag--info`, `.hud-text`, `.risk-critical`, `.risk-high`, `.risk-low`, `.risk-medium`, `.styled-scrollbar`
- **Keyframes:** `osiris-pulse`


## Props

```ts
interface IntelFeedProps {
  data: any;
  onLocate?: (lat: number, lng: number) => void;
}
```

## Styles

The exact rules this component relies on are in [`styles.css`](styles.css).

## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Bring `styles.css` (or port it to Tailwind)
- [ ] Install: `npm i react framer-motion lucide-react`
- [ ] No API dependency
- [ ] Self-contained
- [ ] Our version: `src/` in this folder (not started)
