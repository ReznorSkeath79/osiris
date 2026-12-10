# oi/Workspace

- **Source:** [`src/components/oi/Workspace.tsx`](../../../src/components/oi/Workspace.tsx) (271 lines, client component)
- **Category:** oi · **Replication effort:** M
- **Exports:** `STAGES`, `Workspace`
- **npm deps:** `react`, `framer-motion`, `lucide-react`
- **Internal imports:** `@/lib/oi/client`, `@/lib/oi/layout`, `@/lib/oi/research`, `@/lib/oi/state`, `@/lib/oi/trace`, `@/components/ErrorBoundary`, `./theme`, `./atoms`, `./run`, `./report`, `./lists`, `./ObjectView`, `./TraceView`, `./GraphView`, `./TimelineView`, `./TableView`, `./ObjectSearch`, `./ModeSwitch`
- **API routes called:** none
- **globals.css classes:** `.glass-panel`, `.hud-text`, `.oi-glass`, `.styled-scrollbar`
- **Keyframes:** none


## Props

```ts
export interface WorkspaceProps {
  /** The forecast, or null before there is one. */
  s: RunState | null;
  oi: OiClient;
  selected: string | null;
  onSelect: (key: string | null) => void;
  onLocate: (lat: number, lng: number, zoom?: number) => void;
  onAsk: (agentId: string) => void;
  onTheater?: (on: boolean) => void;
  focus?: boolean;
  onFocus?: () => void;
  following?: boolean;
  onFollow?: () => void;
  /** Forecast or Assist, shared with the docked panel. */
  mode: WorkspaceMode;
  onMode: (m: WorkspaceMode) => void;
  /** What the stage shows, which OI can change from the conversation. */
  stage: Stage;
  onStage: (s: Stage) => void;
  /** The simulation, actors, world and Q&A lists for a run, built by the panel so they share its tab state. */
  lists: ReactNode;
  errorBox: ReactNode;
  /** The conversation. */
  assistView: ReactNode;
  /** The ask form and past forecasts, for before there is a run. */
  askView: ReactNode;
  /** The engine pill, with its sheet. */
  engineMenu: ReactNode;
  onNewForecast: () => void;
  /** Whether OI is in the middle of a reply, for the mark in the top bar. */
  assistBusy?: boolean;
}
```

## Styles

The exact rules this component relies on are in [`styles.css`](styles.css).

## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Bring `styles.css` (or port it to Tailwind)
- [ ] Install: `npm i react framer-motion lucide-react`
- [ ] No API dependency
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
