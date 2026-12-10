# oi/engine

- **Source:** [`src/components/oi/engine.tsx`](../../../src/components/oi/engine.tsx) (433 lines, client component)
- **Category:** oi · **Replication effort:** M
- **Exports:** `EnginePill`, `EngineSheet`, `AskForm`
- **npm deps:** `react`, `framer-motion`, `lucide-react`
- **Internal imports:** `@/lib/oi/providers`, `@/lib/oi/depths`, `@/lib/oi/client`, `@/lib/oi/types`, `./theme`, `./atoms`, `./ModelPicker`
- **API routes called:** `/api/oi/trending`
- **globals.css classes:** `.oi-btn`, `.oi-btn-primary`
- **Keyframes:** none



## Styles

The exact rules this component relies on are in [`styles.css`](styles.css).

## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Bring `styles.css` (or port it to Tailwind)
- [ ] Install: `npm i react framer-motion lucide-react`
- [ ] Stub or reimplement the API routes above (see `src/app/api/`)
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
