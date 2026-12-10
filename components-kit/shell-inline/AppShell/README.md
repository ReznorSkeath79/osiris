# AppShell (inline in page.tsx)

- **Source:** [`src/app/page.tsx`](../../../src/app/page.tsx) (2508 lines) — not a separate component upstream.
- **Contains:** boot splash (letter-by-letter OSIRIS, rings, staged progress), header (logo, ZULU clock, status/layers/entities, $OSIRIS + Support), left category rail with count badges, right tool rail (RECON, SPACE, MARKETS, ALERTS, DRAW, OI, ROUTE, SEARCH, ARCGIS, TERRAIN, REMOTE), view toggle (3D/2D · MAP/SAT), bottom ticker (socials, docs, crypto prices, quake feed, ONLINE).
- **Keyframes used:** `splashScanDrift`
- **Screenshot:** [`../../_screenshots/home.png`](../../_screenshots/home.png)

## Replication checklist

- [ ] Extract splash into its own component
- [ ] Extract header / rails / ticker
- [ ] Our version: `src/` in this folder (not started)
