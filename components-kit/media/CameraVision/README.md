# CameraVision

- **Source:** [`src/components/CameraVision.tsx`](../../../src/components/CameraVision.tsx) (535 lines, client component)
- **Category:** media · **Replication effort:** L
- **Exports:** `CameraVision`, `VisionReport`, `WallReport`
- **npm deps:** `react`, `lucide-react`
- **Internal imports:** `@/lib/camera-wall`, `@/lib/vision/detect`, `@/lib/vision/analysis`, `@/lib/vision/colour`, `@/lib/vision/identify`, `@/lib/vision/store`
- **API routes called:** none
- **globals.css classes:** `.vision-acquire`, `.vision-chip`, `.vision-flash`, `.vision-grow`, `.vision-lock`, `.vision-region`, `.vision-rise`, `.vision-sweep`, `.vision-sweep-loop`
- **Keyframes:** `vision-acquire`, `vision-fade`, `vision-flash`, `vision-grow`, `vision-lock`, `vision-rise`, `vision-sweep`



## Styles

The exact rules this component relies on are in [`styles.css`](styles.css).

## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Bring `styles.css` (or port it to Tailwind)
- [ ] Install: `npm i react lucide-react`
- [ ] No API dependency
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
