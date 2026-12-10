# OsirisMap

- **Source:** [`src/components/OsirisMap.tsx`](../../../src/components/OsirisMap.tsx) (3973 lines, client component)
- **Category:** map · **Replication effort:** L
- **Exports:** —
- **npm deps:** `react`, `maplibre-gl`
- **Internal imports:** `@/lib/draw`, `@/lib/terrain-tiles`, `@/lib/live-clouds`, `@/lib/live-clouds-layer`, `@/lib/wind-layer`, `@/lib/oi/globe`, `@/lib/oi/highlights`, `@/lib/net-intel-arcs`, `@/lib/oi/assist/tools`, `@/lib/satellite-layer`, `@/lib/map-palette`, `@/lib/style-tokens`, `@/lib/malware-intel`, `@/lib/alert-digest`, `@/lib/map-popup`, `@/lib/popup-visuals`, `@/lib/map-click-fx`, `@/components/SatelliteCard`, `@/components/AircraftCard`, `@/lib/orbit`, `@/lib/satellite-live`, `@/components/CctvPreviews`, `@/components/MapControls`, `@/components/WindBar`, `@/components/RainBar`, `@/components/TimeBox`, `@/components/LiveNewsPreviews`, `@/lib/map-terrain`, `@/lib/map-projection`, `@/lib/transit-layer`, `@/lib/lidar/relief-tiles`, `@/lib/basemap/tile-backup`, `@/lib/lidar/map-layers`, `@/lib/lidar/store`
- **API routes called:** `/api/conflicts`
- **globals.css classes:** `.osp-seq-axis`
- **Keyframes:** none


## Props

```ts
interface OsirisMapProps {
  data: any;
  activeLayers: Record<string, boolean>;
  onEntityClick?: (entity: any) => void;
  onMouseCoords?: (coords: { lat: number; lng: number }) => void;
  onRightClick?: (coords: { lat: number; lng: number }) => void;
  onViewStateChange?: (vs: { zoom: number; latitude: number }) => void;
  /** `alertId` also opens that Live Alert's pin once the camera arrives.
   *  `duration` overrides the default 2 s flight. */
  flyToLocation?: { lat: number; lng: number; zoom?: number; alertId?: string; duration?: number; ts: number } | null;
  /** Fires once, when the map has drawn its first complete frame. */
  onReady?: () => void;
  /** Which Live Alerts to pin — the reports the feed is showing. Null pins them all. */
  alertPinIds?: string[] | null;
  projection?: 'mercator' | 'globe';
  terrainEnabled?: boolean;
  terrainRetry?: number;
  terrainFocus?: number;
  onTerrainStatusChange?: (status: TerrainStatus) => void;
  /** Turns a layer off, from the power button on its box (Wind, Rain). */
  onLayerOff?: (key: string) => void;

  mapStyle?: string;
  sweepData?: any;
  scanTargets?: any[];
  demoMode?: boolean;
  theme?: 'core' | 'ghost';
  drawnPolygons?: Array<{ id: string; name: string; geojson: GeoJSON.Feature<GeoJSON.Polygon | GeoJSON.LineString>; color: string }>;
  arcgisLayers?: Array<{ id: string; title: string; geojson: any; color?: string; opacity?: number }>;
  /** ArcGIS panel terrain tools: lidar relief, the field workbench and the profile line. */
  lidar?: LidarMapOverlay | null;
  /** Active draw mode, or null when not drawing. */
  drawMode?: DrawMode | null;
  onDrawProgress?: (p: DrawProgress | null) => void;
  onDrawCancel?: () => void;
  /**
   * Undo / finish / cancel driven from a button rather than the keyboard.
   * Carries a seq so pressing the same button twice still registers.
   */
  drawCommand?: { action: DrawAction["type"]; seq: number } | null;
  onDrawComplete?: (result: DrawResult) => void;
  onMapCenter?: (coords: { lat: number; lng: number; bounds?: { west: number; south: number; east: number; north: number } }) => void;
  /** What the Live Transit layer can see, for the layer panel; null while it is off. */
  onTransitStatus?: (status: TransitStatus | null) => void;
  /** Active turn-by-turn route drawn as a line with origin/destination pins. */
  route?: {
    geometry: { type: 'LineString'; coordinates: [number, number][] };
    from: { lat: number; lng: number };
    to: { lat: number; lng: number };
    /** Unselected alternatives, drawn dimmed behind the active line. */
    alternates?: Array<{ type: 'LineString'; coordinates: [number, number][] }>;
    /** Highlighted portion for the step the operator has selected. */
    activeSegment?: [number, number][] | null;
  } | null;
  /** Live position from the browser — drawn as a pulsing dot with accuracy ring. */
  userLocation?: { lat: number; lng: number; accuracy?: number; heading?: number | null } | null;
  /** Keep the camera centred on userLocation as it moves. */
  followUser?: boolean;
  /** Fired when the operator pans/zooms/rotates while follow mode is on. */
  onFollowInterrupt?: () => void;
  /** Live navigation: tighter zoom and the map turned to face travel direction. */
  navigating?: boolean;
  /** Corroborated endpoint airports for watched aircraft, keyed by icao24. */
  aircraftAirports?: Record<string, Array<{ icao: string; iata?: string; city?: string; lat: number; lng: number }>>;
  /** Hands the page OI's globe layer, so a run draws without re-rendering the map. Null when it goes. */
  onOiGlobe?: (globe: OiGlobe | null) => void;
  /** A piece of OI's analysis was clicked: an arc ("link:<id>") or a point ("a:<actor>", "e:<event>"…); null for empty map. */
  onOiSelect?: (key: string | null) => void;
  /** The pointer is over a piece of OI's analysis, or has left it. */
  onOiHover?: (hover: OiHover | null) => void;
  /** OI's camera started or stopped following the run. */
  onOiFollow?: (following: boolean) => void;
  /** What OI Assist has marked on the map: found things, named places, a searched area. */
  oiHighlight?: Highlight | null;
  /** The cameras open on the camera wall, in their order there: each is ringed and numbered as its tile is. */
  pickedCameras?: { id: string; lat: number; lng: number }[];
}
```

## Styles

The exact rules this component relies on are in [`styles.css`](styles.css).

## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Bring `styles.css` (or port it to Tailwind)
- [ ] Install: `npm i react maplibre-gl`
- [ ] Stub or reimplement the API routes above (see `src/app/api/`)
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
