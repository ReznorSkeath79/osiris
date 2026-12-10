# DrawingToolbar

- **Source:** [`src/components/DrawingToolbar.tsx`](../../../src/components/DrawingToolbar.tsx) (549 lines, client component)
- **Category:** map · **Replication effort:** M
- **Exports:** `calculatePolygonArea`, `calculatePerimeter`, `getNextColor`, `DrawingToolbar`
- **npm deps:** `react`, `framer-motion`, `lucide-react`
- **Internal imports:** `@/lib/draw`, `@/lib/geo`, `@/lib/aoi`, `@/lib/watch`, `@/lib/aoi-export`, `@/lib/cutout`
- **API routes called:** none
- **globals.css classes:** `.glass-panel`, `.styled-scrollbar`
- **Keyframes:** none


## Props

```ts
interface DrawingToolbarProps {
  drawMode: DrawMode | null;
  onSetDrawMode: (m: DrawMode | null) => void;
  progress: DrawProgress | null;
  polygons: DrawnShape[];
  onDeletePolygon: (id: string) => void;
  onClearAll: () => void;
  onExportGeoJSON: () => void;
  selectedPolygon: string | null;
  onSelectPolygon: (id: string | null) => void;
  onRenamePolygon: (id: string, name: string) => void;
  /** Live entity store, swept for whatever falls inside each polygon. */
  data?: Record<string, any>;
  /** Centre the map on a selected object. */
  onLocateEntity?: (lat: number, lng: number) => void;
  /** AOIs currently armed as tripwires. */
  watched?: Set<string>;
  onToggleWatch?: (id: string) => void;
  watchEvents?: WatchEvent[];
  /** The next box drawn opens as a cut-out: its own tab, in 3D, with the cameras and network hosts inside. */
  cutoutArmed?: boolean;
  onArmCutout?: (on: boolean) => void;
  /** Open a box of the map as a cut-out. */
  onCutOut?: (box: LngLatBox) => void;
  /** What happened to the last cut-out: opened, held back by the browser, or too big. */
  cutoutNote?: { text: string; path?: string; error?: boolean } | null;
}
```

## Styles

The exact rules this component relies on are in [`styles.css`](styles.css).

## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Bring `styles.css` (or port it to Tailwind)
- [ ] Install: `npm i react framer-motion lucide-react`
- [ ] No API dependency
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
