# LayerPanel

- **Source:** [`src/components/LayerPanel.tsx`](../../../src/components/LayerPanel.tsx) (574 lines, client component)
- **Category:** panels · **Replication effort:** M
- **Exports:** —
- **npm deps:** `react`, `framer-motion`, `lucide-react`
- **Internal imports:** `./StyleStudio`, `@/lib/map-terrain`
- **API routes called:** none
- **globals.css classes:** none (Tailwind/inline only)
- **Keyframes:** none


## Props

```ts
interface LayerPanelProps {
  data: any;
  activeLayers: any;
  setActiveLayers: React.Dispatch<React.SetStateAction<any>>;
  isMobile?: boolean;
  theme?: 'core' | 'ghost';
  setTheme?: (theme: 'core' | 'ghost') => void;
  /** Server-side capabilities, e.g. { cloudflare: true }. Layers declaring a
   *  `requires` key stay hidden until the matching capability is present. */
  capabilities?: Record<string, boolean>;
  terrainStatus?: TerrainStatus;
  onTerrainRetry?: () => void;
  onTerrainFocus?: () => void;
  on3DModeSelected?: () => void;
  /** False while the splash is up; the rail slides in when it turns true. */
  revealed?: boolean;
  /** A layer's live state in a line, shown under its name in place of its description. */
  liveStatus?: Record<string, string>;
}
```


## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Styles are Tailwind utility classes; port as-is
- [ ] Install: `npm i react framer-motion lucide-react`
- [ ] No API dependency
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
