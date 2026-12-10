# MarketChart

- **Source:** [`src/components/MarketChart.tsx`](../../../src/components/MarketChart.tsx) (254 lines, client component)
- **Category:** panels · **Replication effort:** M
- **Exports:** `MarketChart`
- **npm deps:** `react`, `lightweight-charts`, `lucide-react`
- **Internal imports:** none
- **API routes called:** `/api/markets/history`
- **globals.css classes:** none (Tailwind/inline only)
- **Keyframes:** none


## Props

```ts
interface MarketChartProps {
  symbol: string;
  name: string;
  onClose: () => void;
  /** Taller layout for the maximized panel, where there is room for it. */
  large?: boolean;
}
```


## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Styles are Tailwind utility classes; port as-is
- [ ] Install: `npm i react lightweight-charts lucide-react`
- [ ] Stub or reimplement the API routes above (see `src/app/api/`)
- [ ] Self-contained
- [ ] Our version: `src/` in this folder (not started)
