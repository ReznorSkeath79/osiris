# lidar/LidarPanel

- **Source:** [`src/components/lidar/LidarPanel.tsx`](../../../src/components/lidar/LidarPanel.tsx) (610 lines, client component)
- **Category:** three-d · **Replication effort:** L
- **Exports:** `LidarPanel`
- **npm deps:** `react`, `lucide-react`
- **Internal imports:** `@/lib/lidar/store`, `@/lib/lidar/relief-tiles`, `@/lib/lidar/usgs`, `@/lib/lidar/grid`
- **API routes called:** none
- **globals.css classes:** none (Tailwind/inline only)
- **Keyframes:** none


## Props

```ts
type NumberFieldProps = { value: number; onCommit: (v: number) => void; step: number; suffix: string; aria: string };

/* Keyed by value, so an outside change (best fit, undo) starts a fresh edit. */
function NumberField(props: NumberFieldProps) {
  return <NumberInput key={props.value} {...props} />;
}
```


## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Styles are Tailwind utility classes; port as-is
- [ ] Install: `npm i react lucide-react`
- [ ] No API dependency
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
