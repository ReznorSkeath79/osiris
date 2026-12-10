# CctvPreviews

- **Source:** [`src/components/CctvPreviews.tsx`](../../../src/components/CctvPreviews.tsx) (477 lines, client component)
- **Category:** media · **Replication effort:** L
- **Exports:** —
- **npm deps:** `react`, `lucide-react`, `maplibre-gl`
- **Internal imports:** `@/lib/camera-preview`, `@/lib/map-tile-layout`
- **API routes called:** none
- **globals.css classes:** `.cctv-stem`, `.cctv-stem-down`, `.cctv-stem-up`, `.cctv-tile`
- **Keyframes:** `scan-line-sweep`


## Props

```ts
interface MediaProps {
  cam: PreviewCamera;
  onReady: () => void;
  onFail: () => void;
}
```

## Styles

The exact rules this component relies on are in [`styles.css`](styles.css).

## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Bring `styles.css` (or port it to Tailwind)
- [ ] Install: `npm i react lucide-react maplibre-gl`
- [ ] No API dependency
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
