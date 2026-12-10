# ErrorBoundary

- **Source:** [`src/components/ErrorBoundary.tsx`](../../../src/components/ErrorBoundary.tsx) (62 lines, client component)
- **Category:** shell · **Replication effort:** S
- **Exports:** `ErrorBoundary`
- **npm deps:** `react`
- **Internal imports:** `@/lib/chunk-reload`
- **API routes called:** none
- **globals.css classes:** none (Tailwind/inline only)
- **Keyframes:** none


## Props

```ts
interface Props {
  children: React.ReactNode;
  name?: string;
}
```


## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Styles are Tailwind utility classes; port as-is
- [ ] Install: `npm i react`
- [ ] No API dependency
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
