# oi/theme

- **Source:** [`src/components/oi/theme.ts`](../../../src/components/oi/theme.ts) (105 lines)
- **Category:** oi · **Replication effort:** M
- **Exports:** `T`, `ANCHOR`, `gold`, `alt`, `blue`, `ivory`, `tint`, `toneColor`, `toneInk`, `leanTo`, `LABEL`, `FIELD`, `SOLID`, `pct`, `initials`, `shortName`, `KIND_LABEL`, `KIND_SHORT`, `ago`, `fit`, `smooth`
- **npm deps:** none
- **Internal imports:** `@/lib/oi/types`
- **API routes called:** none
- **globals.css classes:** none (Tailwind/inline only)
- **Keyframes:** none

## Author notes (file header)

```
/**
 * OSIRIS OI: the panel's design tokens.
 *
 * Forecast is gold and black. Gold leads: what is selected, what is live, the
 * prediction. Champagne (`alt`) is its quiet second, and ivory and greys
 * carry the rest. Red is kept for failure. Assist keeps the platform's blue
 * (`blue`), so the two ways of using OI never look alike. In Ghost the same
 * tokens follow that theme's violets.
 *
 * The arcs keep their own three colours, set in the Style Studio; OI shows
 * them only where it draws or explains the arcs (the legend, the graph's
 * lines), never as a way of marking things in its lists.
 */
```



## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Styles are Tailwind utility classes; port as-is
- [ ] No extra npm deps
- [ ] No API dependency
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
