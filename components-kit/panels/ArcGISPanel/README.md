# ArcGISPanel

- **Source:** [`src/components/ArcGISPanel.tsx`](../../../src/components/ArcGISPanel.tsx) (665 lines, client component)
- **Category:** panels · **Replication effort:** L
- **Exports:** `ArcGISPanel`
- **npm deps:** `react`, `framer-motion`, `lucide-react`
- **Internal imports:** `@/components/lidar/LidarPanel`, `@/lib/lidar/store`
- **API routes called:** `/api/arcgis`
- **globals.css classes:** `.skeleton-shimmer`, `.styled-scrollbar`
- **Keyframes:** `skeleton-sweep`


## Props

```ts
export interface ArcGISPanelProps {
  onImportLayer: (layer: { id: string; title: string; url: string; geojson: any; color?: string; opacity?: number }) => void;
  onRemoveLayer: (id: string) => void;
  onUpdateLayer: (id: string, updates: Partial<{ color: string; visible: boolean; opacity: number }>) => void;
  importedLayers: ImportedLayer[];
  mapBounds?: { west: number; south: number; east: number; north: number } | null;
  /** Switch the basemap to satellite imagery — the terrain tools work over it. */
  onSatellite?: () => void;
  /** Move the map, for the terrain tools' example field. */
  onFlyTo?: (lat: number, lng: number, zoom: number) => void;
}
```

## Styles

The exact rules this component relies on are in [`styles.css`](styles.css).

## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Bring `styles.css` (or port it to Tailwind)
- [ ] Install: `npm i react framer-motion lucide-react`
- [ ] Stub or reimplement the API routes above (see `src/app/api/`)
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
