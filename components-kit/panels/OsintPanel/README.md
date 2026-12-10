# OsintPanel

- **Source:** [`src/components/OsintPanel.tsx`](../../../src/components/OsintPanel.tsx) (1760 lines, client component)
- **Category:** panels · **Replication effort:** L
- **Exports:** —
- **npm deps:** `react`, `react-dom`, `framer-motion`, `lucide-react`
- **Internal imports:** `@/lib/osint-utils`, `@/components/ChainBrief`, `@/components/FingerprintSearch`, `@/components/DonBotScan`, `@/components/DigitalDonMark`
- **API routes called:** `/api/osint/cve`, `/api/geo`, `/api/osint/sweep`, `/api/osint/portscan`, `/api/osint/dns`, `/api/osint/certs`, `/api/osint/whois`, `/api/osint/threats`, `/api/osint/bgp`, `/api/osint/mac`, `/api/osint/phone`, `/api/osint/crypto`, `/api/osint/username`, `/api/osint/github`, `/api/scanner`, `/api/osint/ip`
- **globals.css classes:** `.animate-osiris-pulse`, `.glass-panel`, `.gotham-tag`, `.gotham-tag--classified`, `.gotham-tag--info`, `.hud-text`, `.styled-scrollbar`
- **Keyframes:** `osiris-pulse`, `sweep-pulse`


## Props

```ts
interface OsintPanelProps { isOpen?: boolean; onClose?: () => void; isMobile?: boolean; onSweepVisualize?: (data: any) => void; onScanGeolocate?: (target: string, data: any) => void; }

/** A recon result as a flat, readable report for a .txt export. */
function resultsToText(tool: string, query: string, data: unknown): string {
  const lines: string[] = [
    `OSIRIS RECON — ${tool.toUpperCase()}`,
    `Target: ${query || '(none)'}`,
    `Exported: ${new Date().toISOString()}`,
    '',
  ];
  const walk = (v: unknown, indent: string) => {
    if (v === null || v === undefined || v === '') { lines.push(`${indent}(none)`); return; }
    if (Array.isArray(v)) {
      if (!v.length) { lines.push(`${indent}(empty)`); return; }
      v.forEach((item, i) => {
        if (item && typeof item === 'object') { lines.push(`${indent}- [${i}]`); walk(item, `${indent}  `); }
        else lines.push(`${indent}- ${item}`);
      });
      return;
    }
    if (typeof v === 'object') {
      for (const [k, val] of Object.entries(v as Record<string, unknown>)) {
        if (val && typeof val === 'object') { lines.push(`${indent}${k}:`); walk(val, `${indent}  `); }
        else lines.push(`${indent}${k}: ${val}`);
      }
      return;
    }
    lines.push(`${indent}${v}`);
  };
  walk(data, '');
  return lines.join('\n');
}
```

## Styles

The exact rules this component relies on are in [`styles.css`](styles.css).

## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Bring `styles.css` (or port it to Tailwind)
- [ ] Install: `npm i react react-dom framer-motion lucide-react`
- [ ] Stub or reimplement the API routes above (see `src/app/api/`)
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
