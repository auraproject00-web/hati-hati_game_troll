# Hati Hati 2.0 — Technical Audit

**Audit baseline:** `main` at the time this document was prepared  
**Development branch:** `feature/hati-hati-2.0-audit`  
**Product direction:** Modern visual redesign + balanced difficulty  
**Core identity:** Psychological troll platformer for casual players

## 1. Repository snapshot

The repository currently has three root files:

- `index.html` — the complete game implementation (approximately 83 KB; 1,201 lines at audit time).
- `README.md` — short run/deployment notes and a brief description of the code sections.
- `vercel.json` — deployment configuration.

The game is a static web project built with HTML, CSS, Canvas 2D, and vanilla JavaScript. There is no package manager, bundler, framework, or build step. The existing README describes 55 levels.

## 2. Existing systems identified in `index.html`

| Area | Existing implementation | Upgrade implication |
|---|---|---|
| Rendering | Single Canvas element (`#c`), internal 320×180 logical resolution and scale factor | Preserve the logical coordinate system initially; modernize drawing and presentation in controlled steps |
| Main loop | Fixed-step update loop at 1/60 second with `requestAnimationFrame` | Keep deterministic update behavior while separating modules |
| Physics | Gravity, jump/run constants, falling speed, collision helpers | Avoid changing physics during the first visual migration |
| Level data | `LEVELS` data and `ORDER` list in the same file | Extract data only after baseline regression tests exist |
| Player | Sprite tables, palette, character definitions and character selection | Preserve character IDs and gameplay dimensions while replacing artwork/animation |
| Input | Keyboard plus pointer/touch controls, pointer capture and orientation handling | Formalize input mapping and test touch/keyboard parity |
| Audio | Web Audio synthesis and optional music selection/toggle | Keep user preference and gesture-based audio initialization |
| Save | JSON stored under localStorage key `hatihati` | Preserve key and existing fields; add versioned migration rather than resetting progress |
| Troll systems | Fake pause/quit, reverse controls, fake hints/doors/checkpoints and other trap logic | Preserve signature surprises; improve readability and post-trap feedback |
| Death/win | `die()`, `win()`, taunts and death card | Expand feedback and stats without slowing retry |
| UI | Menu, character selection, HUD and controls share the same document | Separate presentation components incrementally |

## 3. Existing level content

The current `ORDER` array contains 55 named levels. The level set already includes concepts such as fake hints, fake doors, fake pause/quit, invisible paths, fragile platforms, moving hazards, fake checkpoints, false loading, fake wins, and a final troll encounter.

**Important:** level names are not a substitute for playtesting. Difficulty scores and exact level changes must be based on observed completion, deaths, confusion, and retry behavior.

## 4. Risks and constraints

1. **Regression risk:** the level builders and gameplay logic are tightly coupled in one large script. Broad rewrites can silently break special traps.
2. **Physics risk:** changing collision dimensions, gravity, jump height, or movement speed can invalidate existing level layouts.
3. **Save compatibility:** replacing or renaming the `hatihati` localStorage object can erase player progress or character selection.
4. **Mobile risk:** touch controls, orientation changes, browser gestures, and pointer capture are already handled in the current file and must remain covered.
5. **Troll fairness:** surprise is part of the game's identity, but a player should be able to understand the cause of death after the event.
6. **Asset risk:** the repository currently has no separate asset folders. New art/audio should be introduced with documented dimensions, formats, and fallbacks.

## 5. Recommended migration order

### Stage A — Baseline and safety
- Keep `main` untouched.
- Capture the current behavior as the reference build.
- Write manual regression cases for start, character select, all input types, level progression, death/retry, music toggle, and save restoration.
- Record current level order and player/save data fields.

### Stage B — Presentation separation
- Extract CSS into `css/` without changing selectors or layout behavior.
- Extract JavaScript into modules only after confirming script loading order and browser compatibility.
- Keep a compatibility entry point and avoid changing gameplay rules in the same commit as file extraction.

### Stage C — Modern visual system
- Define design tokens, typography, color roles, spacing, button states, and responsive rules.
- Redesign menu, level select, HUD, pause/death overlays.
- Upgrade character/environment/trap rendering while preserving collision geometry.

### Stage D — Balanced difficulty
- Playtest all 55 levels with new players.
- Record completion rate, deaths, time-to-complete, hint use, and quit point.
- Tune one level or mechanic at a time; do not rely on level names alone.
- Introduce optional adaptive hints with a clear opt-out and no forced long dialogs.

### Stage E — Retention and release polish
- Add achievements, secret content, and richer statistics after core stability.
- Test desktop, mobile portrait/landscape, keyboard, touch, audio, and save migration.
- Run a full regression pass before merging to `main`.

## 6. Non-negotiable compatibility rules

- Preserve all 55 existing levels unless the owner explicitly approves removal.
- Preserve the five existing playable character choices and their saved selection.
- Preserve the `hatihati` save key and migrate data safely.
- Do not change physics and visual redesign in the same isolated change unless required and tested.
- Keep the project deployable as a static site on Vercel with no mandatory build step unless separately approved.
- Keep the troll identity: humorous, surprising, learnable in hindsight, and not personally insulting.

## 7. Definition of done for the audit stage

- A dedicated feature branch exists.
- The current architecture and constraints are documented.
- The migration sequence and regression risks are explicit.
- No production gameplay behavior has been changed in this audit-only stage.
