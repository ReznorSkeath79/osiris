# OiPanel

- **Source:** [`src/components/OiPanel.tsx`](../../../src/components/OiPanel.tsx) (263 lines, client component)
- **Category:** panels · **Replication effort:** M
- **Exports:** `OiPanel`
- **npm deps:** `react`, `react-dom`, `framer-motion`, `lucide-react`
- **Internal imports:** `@/lib/oi/providers`, `@/lib/oi/client`, `@/lib/oi/research`, `./oi/theme`, `./oi/atoms`, `./oi/ModeSwitch`, `./oi/assist/AssistView`, `@/lib/oi/assist/client`, `./oi/engine`, `./oi/run`, `./oi/lists`, `./oi/ObjectView`, `./oi/Workspace`
- **API routes called:** none
- **globals.css classes:** `.glass-panel`, `.hud-text`, `.oi-glass`, `.styled-scrollbar`
- **Keyframes:** none


## Props

```ts
export interface OiPanelProps {
  oi: OiClient;
  /** What is selected: a node key, or "link:<id>" for an arc. */
  selected: string | null;
  onSelect: (key: string | null) => void;
  onLocate: (lat: number, lng: number, zoom?: number) => void;
  onClose?: () => void;
  /** Inside another container (the phone drawer): no frame of its own, no full screen. */
  embedded?: boolean;
  /** Whether the other map layers are hidden so the analysis stands out, and the switch for it. */
  focus?: boolean;
  onFocus?: () => void;
  /** Full screen: the workspace. */
  theater?: boolean;
  onTheater?: (on: boolean) => void;
  /** Whether the camera is following the run, and the way to ask it to. */
  following?: boolean;
  onFollow?: () => void;
  /** The conversation (it lives in the page, so closing the panel keeps it). */
  assist: AssistClient;
  /** Which way of using OI is showing. */
  mode: OiMode;
  onMode: (m: OiMode) => void;
  /** Read OI's replies aloud. */
  speakOn: boolean;
  onSpeak: (on: boolean) => void;
  /** Put the cursor in the conversation's box when the panel opens. */
  autoFocus?: boolean;
  /** What the workspace's stage shows (globe, graph, timeline, table). */
  stage: Stage;
  onStage: (s: Stage) => void;
}
```

## Styles

The exact rules this component relies on are in [`styles.css`](styles.css).

## Replication checklist

- [ ] Copy tokens from [`../../tokens/tokens.css`](../../tokens/tokens.css)
- [ ] Bring `styles.css` (or port it to Tailwind)
- [ ] Install: `npm i react react-dom framer-motion lucide-react`
- [ ] No API dependency
- [ ] Resolve internal imports (copy or replace)
- [ ] Our version: `src/` in this folder (not started)
