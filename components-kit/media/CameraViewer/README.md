# CameraViewer

- **Source:** [`src/components/CameraViewer.tsx`](../../../src/components/CameraViewer.tsx) (504 lines, client component)
- **Category:** media · **Replication effort:** L
- **Exports:** `CameraViewer`, `CameraCard`
- **npm deps:** `react`, `framer-motion`, `lucide-react`, `hls.js`
- **Internal imports:** `@/lib/camera-feed`, `@/lib/vision/store`, `./CameraVision`
- **API routes called:** `/api/cctv/resolve`
- **globals.css classes:** none (Tailwind/inline only)
- **Keyframes:** `progress-glow-slide`


## Props

```ts
interface CameraViewerProps {
  camera: any | null;
  onClose: () => void;
  onLocate?: (lat: number, lng: number) => void;
  /** The OI panel is open on the right: sit beside it, so OI Assist's conversation stays readable while it looks. */
  besideOi?: boolean;
}
```

## Styles

The exact rules this component relies on are in [`styles.css`](styles.css).

## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Bring `styles.css` (or port it to Tailwind)
- [ ] Install: `npm i react framer-motion lucide-react hls.js`
- [ ] Stub or reimplement the API routes above (see `src/app/api/`)
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
