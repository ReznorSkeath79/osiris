# DrawHud

- **Source:** [`src/components/DrawHud.tsx`](../../../src/components/DrawHud.tsx) (137 lines, client component)
- **Category:** map · **Replication effort:** S
- **Exports:** `DrawHud`
- **npm deps:** `lucide-react`
- **Internal imports:** `@/lib/draw`, `@/lib/geo`
- **API routes called:** none
- **globals.css classes:** none (Tailwind/inline only)
- **Keyframes:** none


## Props

```ts
interface DrawHudProps {
  mode: DrawMode;
  /** What the shape is for, when a tool armed it ("CUT OUT", "FIELD"); defaults to the shape's name. */
  title?: string;
  progress: DrawProgress | null;
  onUndo: () => void;
  onFinish: () => void;
  onCancel: () => void;
}
```


## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Styles are Tailwind utility classes; port as-is
- [ ] Install: `npm i lucide-react`
- [ ] No API dependency
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
