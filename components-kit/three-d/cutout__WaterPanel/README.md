# cutout/WaterPanel

- **Source:** [`src/components/cutout/WaterPanel.tsx`](../../../src/components/cutout/WaterPanel.tsx) (256 lines, client component)
- **Category:** three-d · **Replication effort:** S
- **Exports:** `clock`, `depthText`, `WaterPanel`
- **npm deps:** `lucide-react`
- **Internal imports:** `@/lib/lidar/rain`, `@/lib/cutout-water`, `@/lib/cutout-hydro`, `@/lib/lidar/usgs`
- **API routes called:** none
- **globals.css classes:** none (Tailwind/inline only)
- **Keyframes:** none


## Props

```ts
export interface WaterPanelProps {
  ready: boolean;
  mode: WaterMode;
  onMode: (m: WaterMode) => void;
  rain: RainSettings;
  onRain: (s: RainSettings) => void;
  running: boolean;
  onPlay: (on: boolean) => void;
  onReset: () => void;
  stats: RainStats | null;
  detail: FlowDetail;
  onDetail: (d: FlowDetail) => void;
  flow: FlowSummary | null;
  levelFt: number;
  rangeFt: [number, number];
  onLevel: (ft: number) => void;
  flood: FloodSummary | null;
}
```


## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Styles are Tailwind utility classes; port as-is
- [ ] Install: `npm i lucide-react`
- [ ] No API dependency
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
