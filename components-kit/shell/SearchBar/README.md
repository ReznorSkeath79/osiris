# SearchBar

- **Source:** [`src/components/SearchBar.tsx`](../../../src/components/SearchBar.tsx) (332 lines, client component)
- **Category:** shell · **Replication effort:** M
- **Exports:** `SearchBar`
- **npm deps:** `react`, `lucide-react`
- **Internal imports:** `@/lib/geosearch`, `@/lib/recent-places`, `./places`
- **API routes called:** `/api/geo`
- **globals.css classes:** `.active`, `.glass-panel`, `.styled-scrollbar`, `.tool-glass`, `.tool-scan`
- **Keyframes:** `tool-scan`


## Props

```ts
interface SearchBarProps {
  onLocate: (lat: number, lng: number, zoom?: number) => void;
  /** Where the map is looking. Results near it rank first, and each shows how far it is. */
  center?: { lat: number; lng: number } | null;
  /** Close the panel: Esc on an empty box, a click elsewhere, or a pick. */
  onClose?: () => void;
  /** Hand a place to Directions as the destination. */
  onDirections?: (place: PlaceLike) => void;
  /** Inside another container (the phone drawer): no frame of its own. */
  embedded?: boolean;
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
