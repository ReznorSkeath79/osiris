# FlightWatchPanel

- **Source:** [`src/components/FlightWatchPanel.tsx`](../../../src/components/FlightWatchPanel.tsx) (306 lines, client component)
- **Category:** panels · **Replication effort:** M
- **Exports:** `greatCircleKm`, `onCorridor`, `resolveEndpoints`, `toFeet`, `formatAlt`, `FlightWatchPanel`
- **npm deps:** `react`, `lucide-react`
- **Internal imports:** none
- **API routes called:** `/api/aircraft`, `/api/flight-route`
- **globals.css classes:** `.glass-panel`
- **Keyframes:** none


## Props

```ts
interface FlightWatchPanelProps {
  watched: WatchedFlight[];
  /** Current telemetry keyed by icao24, from the live feed. */
  telemetry: Record<string, FlightTelemetry>;
  onRemove: (icao24: string) => void;
  onLocate: (lat: number, lng: number) => void;
  /** Resolved identity + flown track, so the map can draw each path. */
  onDetail: (icao24: string, detail: AircraftDetail | null) => void;
}
```

## Styles

The exact rules this component relies on are in [`styles.css`](styles.css).

## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Bring `styles.css` (or port it to Tailwind)
- [ ] Install: `npm i react lucide-react`
- [ ] Stub or reimplement the API routes above (see `src/app/api/`)
- [ ] Self-contained
- [ ] Our version: `src/` in this folder (not started)
