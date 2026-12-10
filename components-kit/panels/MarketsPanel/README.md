# MarketsPanel

- **Source:** [`src/components/MarketsPanel.tsx`](../../../src/components/MarketsPanel.tsx) (713 lines, client component)
- **Category:** panels · **Replication effort:** L
- **Exports:** `MarketsPanel`
- **npm deps:** `react`, `react-dom`, `next`, `framer-motion`, `lucide-react`
- **Internal imports:** `./AiOverview`, `./DonBotScan`, `./DigitalDonMark`, `@/lib/markets`
- **API routes called:** none
- **globals.css classes:** `.active`, `.animate-osiris-pulse`, `.glass-panel`, `.gotham-tag`, `.gotham-tag--classified`, `.hud-text`, `.styled-scrollbar`
- **Keyframes:** `osiris-pulse`


## Props

```ts
interface MarketsPanelProps { data: any; spaceWeather?: any; }

/** The theme's own colours, so Ghost and every other theme recolour this too. */
const T = {
  accent: 'var(--gold-primary)',
  text: 'var(--text-primary)',
  dim: 'var(--text-secondary)',
  faint: 'var(--text-muted)',
  line: 'var(--border-primary)',
  up: 'var(--alert-green)',
  down: 'var(--alert-red)',
  alert: 'var(--alert-orange)',
}
```

## Styles

The exact rules this component relies on are in [`styles.css`](styles.css).

## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Bring `styles.css` (or port it to Tailwind)
- [ ] Install: `npm i react react-dom next framer-motion lucide-react`
- [ ] No API dependency
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
