# OSIRIS fork — log

## 2026-12-10 — Forked upstream, added components-kit
- Forked simplifaisoul/osiris (MIT) to ReznorSkeath79/osiris; `upstream` remote set. Live site read with REA (headless Chrome over CDP): Next.js 16 + MapLibre globe + Three.js + Tailwind v4, gold/cyan HUD on near-black.
- Branch `components-kit`: `components-kit/scripts/inventory.mjs` generates one folder per component (75 + inline AppShell) with source link, props, deps, API routes, and the exact globals.css rules/keyframes; plus tokens, INDEX.md, inventory.json. Class detection cross-checked against grep (0 misses).
- Rerun after `git merge upstream/master`. Our replicas go in `components-kit/replicas/` (never touched by the generator).
- Not done: no component replicated yet; master left as a clean mirror of upstream.
