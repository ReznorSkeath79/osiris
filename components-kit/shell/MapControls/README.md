# MapControls

- **Source:** [`src/components/MapControls.tsx`](../../../src/components/MapControls.tsx) (89 lines, client component)
- **Category:** shell · **Replication effort:** M
- **Exports:** `MapControls`
- **npm deps:** `react`, `framer-motion`, `lucide-react`, `maplibre-gl`
- **Internal imports:** `@/lib/map-camera-controls`
- **API routes called:** none
- **globals.css classes:** none (Tailwind/inline only)
- **Keyframes:** none


## Props

```ts
interface MapControlsProps {
  mapRef: React.RefObject<MlMap | null>;
  onInteract?: () => void;
}
```


## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Styles are Tailwind utility classes; port as-is
- [ ] Install: `npm i react framer-motion lucide-react maplibre-gl`
- [ ] No API dependency
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
