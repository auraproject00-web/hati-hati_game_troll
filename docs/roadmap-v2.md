# Hati Hati 2.0 — Implementation Roadmap

## Product brief

**Positioning:** Modern psychological troll platformer  
**Audience:** Casual players  
**Design promise:** Easy to understand, surprising to master, funny enough to retry.

### Pillars
1. **Surprise:** traps challenge assumptions, not basic input reliability.
2. **Humor:** death feedback teases the situation, never insults the player.
3. **Fair hindsight:** after a trap triggers, the player can understand what happened.
4. **Low friction:** restart is quick; hints are optional; mobile controls are comfortable.

## Scope and priorities

### P0 — Core 2.0
- Modern responsive main menu and character select.
- Modern HUD, pause overlay, death/retry overlay, and level selection.
- Visual upgrade for the five existing characters.
- Environment and trap visual feedback (telegraphs, particles, impact feedback).
- Reliable keyboard and touch controls.
- Save compatibility and basic player statistics.
- Regression coverage for all 55 levels.

### P1 — Gameplay quality
- Balanced difficulty pass across all 55 levels.
- Optional adaptive hints after repeated failures.
- Trap-specific death messages and clearer cause/effect feedback.
- Improved checkpoints and fast retry.
- Secret paths and selected new trap variants, only after existing levels are stable.

### P2 — Retention
- Achievements and unlockable cosmetic rewards.
- Troll collection / discovered-trap gallery.
- Secret levels.
- Per-level records and player statistics.
- Optional daily challenge (only if the project later adopts a suitable persistence strategy).

### P3 — Release polish
- Performance and asset loading optimization.
- Accessibility: readable contrast, scalable controls, reduced-motion option.
- Desktop/mobile browser test matrix.
- Release notes, screenshots, and updated README.

## Balanced difficulty model

Use a target curve as a playtest hypothesis, not a fixed score imposed on the current levels:

| Level range | Intended role | Design goal |
|---|---|---|
| 1–5 | Onboarding | Teach movement, jump timing, and one simple surprise at a time |
| 6–10 | Early confidence | Introduce fake cues with readable consequences |
| 11–20 | Skill building | Combine familiar hazards and introduce timing |
| 21–30 | Intermediate challenge | Multi-step traps, moving hazards, and controlled pressure |
| 31–40 | Advanced | Require observation, timing, and learned mechanics |
| 41–50 | Expert | Combine mechanics while preserving clear feedback |
| 51–55 | Finale | Deliver the strongest troll ideas and satisfying payoff |

### Level playtest record

For every level, record:
- First-attempt completion (yes/no).
- Number of deaths before completion.
- Time to completion.
- Whether the player understood the cause of each death.
- Whether the player used a hint.
- Whether the player wanted to retry.
- Where the player quit, if applicable.

Tune a level when multiple testers show the same confusion or disproportionate failure. Do not make every death harmless; keep the surprise, but make recovery fast.

## Proposed design system

Initial visual direction:
- Deep charcoal/navy surfaces with restrained electric-blue and violet accents.
- Warm orange for warning/attention and coral red for danger.
- Clear sans-serif typography and strong readable hierarchy.
- Rounded but compact controls with visible focus/pressed/disabled states.
- Canvas world art remains distinct from HTML UI overlays.
- Motion should reinforce gameplay; provide a reduced-motion option for large shakes/flashes.

## Target code organization

Move toward this structure incrementally; do not create empty modules just to match a diagram:

```text
assets/
  images/{characters,environments,traps,ui}/
  audio/{music,sfx}/
  fonts/
css/
  tokens.css
  layout.css
  game-ui.css
  responsive.css
js/
  core/{game-loop,engine,physics,collision,input}.js
  gameplay/{player,levels,traps,difficulty}.js
  systems/{save,statistics,achievements,hints,audio}.js
  ui/{main-menu,level-select,hud,death-screen,settings}.js
docs/
  technical-audit-v2.md
  roadmap-v2.md
```

The current project has no build system. Choose native ES modules only after verifying Vercel/static hosting behavior and script dependencies. A single extraction should be small enough to review and test.

## Suggested sprint sequence

1. **Sprint 1 — Audit & regression baseline:** document behavior and test all critical systems.
2. **Sprint 2 — Safe code separation:** extract CSS first, then small JavaScript modules without behavior changes.
3. **Sprint 3 — Modern UI:** menu, character select, HUD, pause/death overlays, responsive layout.
4. **Sprint 4 — Visual gameplay:** character animation, environment layers, trap telegraphs and effects.
5. **Sprint 5 — Difficulty and feedback:** 55-level playtest, adaptive hints, death feedback, checkpoints.
6. **Sprint 6 — Retention:** achievements, records, troll gallery, secret content.
7. **Sprint 7 — Release QA:** browser/device matrix, save migration, performance, documentation.

## Acceptance checklist for 2.0

- [ ] Existing 55 levels remain playable.
- [ ] Five character options remain selectable and persist.
- [ ] Keyboard and touch controls work, including orientation changes.
- [ ] Existing progress loads from the old `hatihati` save.
- [ ] Death, retry, level completion, and music controls work.
- [ ] No new UI blocks essential gameplay or hides critical hazards.
- [ ] Difficulty decisions are supported by playtest notes.
- [ ] Static Vercel deployment continues to work.
- [ ] No console errors or unhandled asset failures in supported browsers.

## Current stage status

**Stage 1 — Technical audit and planning:** documented on the feature branch.  
**Next implementation task:** establish a manual regression checklist and begin safe CSS extraction.  
**Not yet done:** visual redesign, gameplay changes, asset creation, and difficulty retuning.
