# 02 — UX and Visual Design Specification

## 1. Design direction: Midnight Atelier

ChessMind should feel like an elegant chess studio: quiet, tactile, precise and intellectually inviting. It must not imitate Chess.com layouts, protected palettes, piece designs, icons, names or sounds. Use original artwork and original audio assets.

### Design tokens

| Token | Value | Usage |
|---|---|---|
| `bg-primary` | `#101725` | Main app canvas |
| `bg-panel` | `#182335` | Side panels |
| `surface-raised` | `#202E43` | Cards, menus, overlays |
| `board-light` | `#E9DFC9` | Light square |
| `board-dark` | `#78917C` | Dark square |
| `accent-positive` | `#61C59A` | Supported positive state, best line indicator |
| `accent-warning` | `#E9B66B` | Caution, uncertain state |
| `accent-error` | `#ED7777` | Error and rejected claim |
| `accent-ai` | `#AA91ED` | Coach interaction and evidence focus |
| `text-primary` | `#F3F2ED` | Main text |
| `text-secondary` | `#A5B1C1` | Secondary labels |

All text/background combinations must pass contrast checks. Do not use colour as the only carrier of meaning. Add icons, text labels, line styles or patterns. Test the palette in normal, high-contrast and colour-vision simulations.

### Typography and spacing

- Use a legible sans-serif for UI; use tabular numerals for evaluation and metrics.
- Use a restrained editorial serif only for occasional large page headings if it remains readable.
- Establish a 4 px base spacing scale.
- Use 8 px/12 px/16 px/24 px/32 px common gaps.
- Prefer 8–12 px radii for panels; do not over-round every control.
- Keep board and move text high contrast.
- Avoid decorative gradients behind important chess evidence.

## 2. Navigation

Primary navigation:

1. Home
2. Analysis
3. Learning (Release 2)
4. My Chess DNA (Release 2)
5. History
6. Settings

Contextual pages/panels:

- Import Game
- Game Autopsy
- Counterfactual Lab
- Coach session
- Opening Lab (Release 3)
- Historical Examples (Release 3)

Do not expose all later-release pages as dead navigation items in Release 1. Hide them or mark them as unavailable only if there is a deliberate preview strategy.

## 3. Required screens

### UX-001 Home / dashboard

Purpose: answer “What should I do next?”

Must show:
- One primary action: Analyse a game.
- Secondary action: continue latest analysis.
- One next learning action if a review is due.
- Recent games with date, result and analysis status.
- A small “recent discovery” card only when there is evidence for it.

States:
- Empty: show a sample PGN and a clear import action.
- Loading: skeletons with stable layout.
- Error: retry and support details.
- Signed-out: demo or sign-in entry, not fabricated user stats.

### UX-002 Import Game

Input methods:
- Upload `.pgn` file.
- Paste PGN text.
- Enter FEN for a standalone position.
- Sample game.

Must show size/type limits, import progress, PGN validation errors, player/date metadata and a preview before saving. Do not silently truncate long input. Treat PGN comments and headers as untrusted text.

### UX-003 Analysis Workspace — primary product screen

Desktop layout:
- Left 60–65%: board, evaluation, move list and navigation.
- Right 35–40%: contextual panel.
- Bottom strip: game timeline and critical moment markers.

The board is the visual anchor. The right panel has four contextual modes:

- **Explain:** best move, main idea, evidence-backed claims.
- **Compare:** played move and alternatives, line trees and evaluation comparison.
- **Ask:** position-aware text coach.
- **Remember:** save a note or concept from this position.

Must show:
- Player names/ratings only when present in source data.
- Side to move and current move number.
- Engine evaluation with perspective and search status.
- Selected branch identity.
- Engine version/settings access in an analysis details area.
- Clear provisional/complete state.

The board component receives position, orientation, legal interaction mode, highlights, arrows and active branch. It must not decide the engine's preferred move.

### UX-004 Game Autopsy

Show a compact list of 3–7 candidate critical moments, not every tiny evaluation fluctuation. Each moment includes the move, classification, reason for selection, confidence, and link to the position. Let the user hide low-confidence moments.

### UX-005 Counterfactual Lab

Show one shared root position and independent branch tabs or columns:

1. Best engine-supported candidate.
2. Player's played/intended move.
3. One alternative selected by the user.

Each branch has a stable ID, parent ID, root move, analysis status and independent continuation. Switching branches must never overwrite the original game or another branch. Compare evaluation only when search budgets and engine settings are sufficiently comparable; otherwise label the comparison.

### UX-006 Evidence view

Every claim that supports “Show me why” is clickable. Selecting a claim:
- Identifies evidence status: rule-verified, engine-supported, measured feature or interpretation.
- Highlights relevant squares/pieces.
- Navigates to the supporting line.
- Explains the evidence in short language.
- Shows uncertainty and limitations where applicable.

Do not imply that a strategic interpretation is a mathematical proof when it is only supported by engine lines and structural features.

### UX-007 Coach panel

- Shows the active game, position, branch and side-to-move context.
- Text input always available in Release 1.
- Displays which analysis/tool is running in understandable terms.
- Supports follow-up questions.
- Offers “Explain simply”, “Show the line”, “Challenge my move” and “Save this lesson”.
- Does not repeat a long explanation when a concise response is sufficient.

### UX-008 Thought Replay (Release 2)

Prompt: “What were you trying to achieve here?” Support text and voice. Clearly label saved content as “Your reported thinking” or “Your recollection”. Never claim the system recorded the user's internal thought process. Let users edit/delete the record and choose whether raw audio is retained.

### UX-009 Learning review (Release 2)

No-spoiler first. Show one new position, one clear task and optional hint levels. After the attempt, reveal relevant evidence. Ask for an explanation occasionally to distinguish move recognition from concept understanding. Show why the item is due, not manipulative streak pressure.

### UX-010 My Chess DNA (Release 2)

Show skill dimensions with sample counts, context filters and confidence labels. Prefer “emerging pattern” over definitive personality labels. Allow the user to inspect games/positions behind any diagnosis. Show “insufficient evidence” when sample size is too small.

### UX-011 Integrations and history (Release 3)

Clearly show the source, import date, provider identifiers and permissions. Do not request broader provider access than needed. Show historical sample size and filters separately from engine recommendation.

## 4. Responsive behavior

- Desktop is the primary workspace target.
- Tablet: stack the right panel below or beside the board based on width; preserve board usability.
- Mobile: board first, horizontal or compact tabs for Explain/Compare/Ask/Remember; avoid tiny side-by-side boards. Counterfactual comparison can switch between branches rather than show three squeezed boards.
- Do not hide key accessibility controls on mobile.

## 5. Interaction and motion

Initial design targets:
- Piece movement: 160–220 ms.
- Panel transition: 180–240 ms.
- Small feedback: 100–160 ms.
- Full scene transition: 250–350 ms.

Motion must explain change, not decorate. One subtle pulse is enough for an evidence square. Respect `prefers-reduced-motion`; every state change remains understandable without animation. Use original sound assets only; sound and voice volume must be controlled separately.

## 6. Global UI states

Every async component must define:
- Idle.
- Loading/queued.
- Running with progress where available.
- Partial/provisional result.
- Complete.
- Failed with retry or recovery.
- Cancelled.
- Empty/no result.

Do not show fake progress percentages when no measurable progress is available. Prefer stages such as “Queued”, “Searching candidate moves”, “Validating lines” and “Preparing explanation”.

## 7. Accessibility requirements

- Keyboard-operable navigation and primary controls.
- Board coordinates and move notation available to screen readers.
- Move entry alternatives to drag-and-drop.
- Visible focus states.
- Sufficient contrast.
- Descriptive button names.
- Reduced-motion mode.
- Do not use colour alone to identify best/worst moves or claim status.
