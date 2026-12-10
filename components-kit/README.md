# OSIRIS components kit

A map of every UI component in this fork of [simplifaisoul/osiris](https://github.com/simplifaisoul/osiris)
(MIT), so we can lift individual pieces into our own apps. One folder per component, grouped by category,
each with its source link, props, dependencies, API routes, and the exact `globals.css` rules and keyframes it needs.

- **[INDEX.md](INDEX.md)**: every component with lines, effort, deps, routes, CSS and keyframe counts.
- **[tokens/](tokens/)**: design tokens (`tokens.css`, `tokens.json`) and all 65 keyframes (`keyframes.css`).
- **[inventory.json](inventory.json)**: the same data, machine-readable.
- **[_screenshots/home.png](_screenshots/home.png)**: the live site, 1600×1000, captured 2026-12-10.

## Regenerate

Everything except this README and `_screenshots/` is generated from the source. After pulling upstream, rerun:

```bash
git fetch upstream && git merge upstream/master
node components-kit/scripts/inventory.mjs
```

The script deletes and rewrites the category folders. Put our own replicated code somewhere it won't touch
(see Conventions below).

## Stack (from `package.json` and the live bundle)

| Layer | Library |
|---|---|
| Framework | Next.js 16 (App Router, Turbopack), React 19 |
| Globe and map | MapLibre GL 6.7 via `react-map-gl` (globe projection) |
| 3D | Three.js 0.187 (satellite and aircraft models, lidar, style studio) |
| Styling | Tailwind CSS v4 plus a 2,900-line `globals.css` of custom classes |
| Motion | framer-motion 12, CSS keyframes |
| Icons | lucide-react |
| Charts | lightweight-charts (markets), react-force-graph-2d (OI graph) |
| Other | hls.js (live cameras), satellite.js (orbits), onnxruntime-web (YOLOX nano object detection in camera vision) |

## Design language

- **Palette:** near-black void (`--bg-void #04040a`, `--bg-primary #06060c`), gold primary (`--gold-primary #d4af37`),
  cyan secondary (`--cyan-primary #00e5ff`), alert red/orange/green/blue. Borders are gold at 8–40% alpha.
- **Type:** JetBrains Mono for all HUD text (wide tracking, uppercase labels), Inter for body.
- **Surfaces:** `.glass-panel` (translucent `--bg-panel` + blur + gold hairline border), `.glass-panel-interactive`, `.hud-label` / `.hud-value`.
- **Motion:** boot splash (`splash-*`), scan lines (`scan-line-sweep`, `crt-scanlines`), threat pulses by level,
  `ticker-scroll` for the bottom feed, radar sweep, and a weather-icon set (`wx-*`).
- **Layout:** full-bleed globe, header strip top-left, icon rails on both edges with count badges, view toggle
  bottom-left, scrolling data ticker at the bottom. `--edge-pad` and `--panel-gap` shrink at smaller breakpoints.

## Good first picks

Small, self-contained, and visually central to the look:

1. **AppShell splash**: `shell-inline/AppShell` (keyframes only, no deps).
2. **Glass panel + HUD labels**: the classes in `tokens/` and any panel's `styles.css`.
3. **GlobalStatusBar**: the bottom ticker (`ticker-scroll`).
4. **TimeBox**, **ScaleBar**, **MapControls**: small HUD widgets.
5. **LayerPanel**: the layer toggle list, a good template for any side panel.

`OsirisMap` (3,970 lines) and `OsintPanel` (1,760 lines) are the heavy ones; take patterns from them rather than copying whole.

## Conventions for our replicas

- Put our version of a component in `components-kit/replicas/<Component>/`. The generator never touches `replicas/`.
- Keep the upstream source untouched under `src/` so `git merge upstream/master` stays clean.
- Track progress in `replicas/<Component>/NOTES.md`; the generated README is overwritten on every run.
