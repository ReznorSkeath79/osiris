# DirectionsBar

- **Source:** [`src/components/DirectionsBar.tsx`](../../../src/components/DirectionsBar.tsx) (996 lines, client component)
- **Category:** map · **Replication effort:** L
- **Exports:** `formatDistance`, `haversine`, `nextManeuver`, `elevationPath`, `arrivalTime`, `segmentBetween`, `formatDuration`, `viaRoad`, `DirectionsBar`
- **npm deps:** `react`, `lucide-react`
- **Internal imports:** `@/lib/geosearch`, `@/lib/recent-places`, `./places`
- **API routes called:** `/api/directions`, `/api/geo`
- **globals.css classes:** `.animate-osiris-pulse`, `.glass-panel`, `.instrument-sample`, `.styled-scrollbar`, `.tool-btn-primary`, `.tool-glass`
- **Keyframes:** `osiris-pulse`


## Props

```ts
interface DirectionsBarProps {
  onRoute: (route: (RouteResult & {
    from: Place;
    to: Place;
    alternates?: Array<{ type: 'LineString'; coordinates: [number, number][] }>;
    activeSegment?: [number, number][] | null;
  }) | null) => void;
  onLocate?: (lat: number, lng: number, zoom?: number) => void;
  onClose?: () => void;
  /** Current map centre — biases search toward what the operator is looking at. */
  center?: { lat: number; lng: number } | null;
  /** Live position, when tracking is on, so the map can draw the dot. */
  onLiveLocation?: (loc: LiveLocation | null) => void;
  /** Selected step segment, for highlighting the leg on the map. */
  onActiveSegment?: (seg: [number, number][] | null) => void;
  onFollowChange?: (follow: boolean) => void;
  /**
   * Hand the chosen route to the parent to drive live navigation, with the
   * plan behind it, so a re-plan on the way keeps the same stops and options.
   */
  onStartNavigation?: (route: RouteResult, destinationLabel: string, plan: TripPlan) => void;
  /** A destination to open with, handed over from Search ("Directions to here"). */
  initialTo?: Place | null;
}
```

## Styles

The exact rules this component relies on are in [`styles.css`](styles.css).

## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Bring `styles.css` (or port it to Tailwind)
- [ ] Install: `npm i react lucide-react`
- [ ] Stub or reimplement the API routes above (see `src/app/api/`)
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
