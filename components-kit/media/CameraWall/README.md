# CameraWall

- **Source:** [`src/components/CameraWall.tsx`](../../../src/components/CameraWall.tsx) (171 lines, client component)
- **Category:** media · **Replication effort:** M
- **Exports:** `CameraWall`
- **npm deps:** `react`, `framer-motion`, `lucide-react`
- **Internal imports:** `@/lib/camera-wall`, `@/lib/vision/store`, `./CameraViewer`, `./CameraVision`
- **API routes called:** none
- **globals.css classes:** none (Tailwind/inline only)
- **Keyframes:** none


## Props

```ts
type CameraCardProps } from './CameraViewer';
import { WallReport } from './CameraVision';

/**
 * OSIRIS camera wall: every camera the reader has open, up to eight, side by
 * side. One camera is the familiar viewer; a second click on the map makes it
 * a wall, each camera a numbered tile (its marker on the map carries the same
 * number) with its own Analyze and Watch. Analyze All and Watch All look
 * through every camera whose picture can be read at once, each counted on this
 * device, and the totals across them are told under the tiles.
 *
 * The tiles keep their place in one grid whatever the count, so a camera
 * already playing, or being watched, carries on while others are added.
 */

const WATCH_SECONDS = 30;
/** The wall's width on a larger screen, by its columns. */
const WIDTH: Record<number, number> = { 1: 480, 2: 760, 3: 960, 4: 1180 };

interface CameraWallProps {
  cameras: CameraCardProps['camera'][];
  onClose: (id: string) => void;
  onCloseAll: () => void;
  onLocate: (lat: number, lng: number) => void;
  /** The OI panel is open on the right: sit beside it. */
  besideOi?: boolean;
  /** Something to tell the reader for a moment, such as a full wall. */
  notice?: { text: string; ts: number } | null;
  /** A camera clicked again: its tile flashes. */
  pulse?: { id: string; ts: number } | null;
}
```


## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Styles are Tailwind utility classes; port as-is
- [ ] Install: `npm i react framer-motion lucide-react`
- [ ] No API dependency
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
