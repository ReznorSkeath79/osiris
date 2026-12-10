# SharePanel

- **Source:** [`src/components/SharePanel.tsx`](../../../src/components/SharePanel.tsx) (165 lines, client component)
- **Category:** panels · **Replication effort:** M
- **Exports:** `SharePanel`
- **npm deps:** `react`, `framer-motion`, `lucide-react`
- **Internal imports:** none
- **API routes called:** none
- **globals.css classes:** `.glass-panel`, `.hud-text`, `.osiris-glow`
- **Keyframes:** none


## Props

```ts
interface SharePanelProps {
  mapView: { zoom: number; latitude: number; longitude?: number };
  activeLayers: Record<string, boolean>;
  mouseCoords?: { lat: number; lng: number } | null;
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
