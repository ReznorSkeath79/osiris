# NavigationView

- **Source:** [`src/components/NavigationView.tsx`](../../../src/components/NavigationView.tsx) (282 lines, client component)
- **Category:** map · **Replication effort:** M
- **Exports:** `navDistance`, `navDuration`, `NavigationView`
- **npm deps:** `react`, `lucide-react`
- **Internal imports:** `@/lib/navigation`
- **API routes called:** none
- **globals.css classes:** `.glass-panel`, `.tool-glass`
- **Keyframes:** none


## Props

```ts
interface NavigationViewProps {
  route: NavRoute;
  destinationLabel: string;
  /** Position feed; the parent owns the geolocation watch. */
  fix: NavFix | null;
  onExit: () => void;
  /** Ask the parent to recompute the route from the current position. */
  onReroute: (from: { lat: number; lng: number }) => void;
  /** Snapped position + progress, so the map can follow and draw. */
  onProgress?: (p: NavProgress | null) => void;
  /** Whether the map is currently locked to the driver. */
  following?: boolean;
  /** Re-lock the camera after the operator has looked around. */
  onRecenter?: () => void;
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
