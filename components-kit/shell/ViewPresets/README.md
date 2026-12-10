# ViewPresets

- **Source:** [`src/components/ViewPresets.tsx`](../../../src/components/ViewPresets.tsx) (56 lines, client component)
- **Category:** shell · **Replication effort:** S
- **Exports:** `ViewPresets`
- **npm deps:** `framer-motion`, `lucide-react`
- **Internal imports:** none
- **API routes called:** none
- **globals.css classes:** `.animate-osiris-pulse`, `.glass-panel`, `.gotham-tag`, `.gotham-tag--critical`, `.hud-text`
- **Keyframes:** `osiris-pulse`


## Props

```ts
interface ViewPresetsProps {
  onNavigate: (lat: number, lng: number, zoom: number) => void;
}
```

## Styles

The exact rules this component relies on are in [`styles.css`](styles.css).

## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Bring `styles.css` (or port it to Tailwind)
- [ ] Install: `npm i framer-motion lucide-react`
- [ ] No API dependency
- [ ] Self-contained
- [ ] Our version: `src/` in this folder (not started)
