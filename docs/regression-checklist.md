# Hati Hati 2.0 — Manual Regression Checklist

Run this checklist against the original `main` build and after each migration change. Record browser/device, pass/fail, and notes. Do not mark a test passed without executing it.

## A. Startup and menu
- [ ] Page loads without JavaScript console errors.
- [ ] Canvas is visible and correctly scaled.
- [ ] Main menu renders and Enter starts the game.
- [ ] Character selection opens, changes character, and returns correctly.
- [ ] Music toggle works after a user gesture and remembers its preference.

## B. Controls
- [ ] Keyboard left/right movement works.
- [ ] Keyboard jump works with Space, Arrow Up, and W.
- [ ] Touch left/right/jump buttons work independently.
- [ ] Holding a touch control and releasing it clears the input.
- [ ] Switching tabs or losing window focus does not leave movement stuck.
- [ ] Portrait and landscape orientation changes do not hide controls.
- [ ] Browser double-tap zoom / multi-touch gestures do not interrupt gameplay.

## C. Core gameplay
- [ ] Player collides with solid terrain consistently.
- [ ] Jump buffering and coyote-time behavior remain responsive.
- [ ] Player cannot pass through walls/floors during normal movement.
- [ ] Death triggers once per event and does not double-count.
- [ ] Retry returns to the correct level and spawn position.
- [ ] Completing a level advances to the correct next level.
- [ ] Level order contains all 55 expected entries.

## D. Troll mechanics
- [ ] Fake door / moving door / locked door behaviors remain intact.
- [ ] Fake pause and fake quit behavior remain intentional.
- [ ] Reverse-control and troll-touch-control behavior remain correct.
- [ ] Invisible / fragile / moving / falling hazards still behave as designed.
- [ ] Fake checkpoint, fake hint, fake loading, and fake win behavior remain intact.
- [ ] Special level-specific mechanics are manually checked, not inferred from generic tests.

## E. Save compatibility
- [ ] Existing `localStorage["hatihati"]` data loads.
- [ ] Current level/progress remains intact after reload.
- [ ] Selected character remains intact after reload.
- [ ] Music preference remains intact after reload.
- [ ] Invalid or partial save JSON does not crash startup.
- [ ] Reset-death control changes only the intended death counters.

## F. Visual and responsive checks
- [ ] Canvas keeps the intended aspect ratio and logical resolution.
- [ ] HUD/menu text remains readable at narrow viewport widths.
- [ ] Touch targets remain comfortably tappable.
- [ ] Safe-area insets do not cover important controls on mobile.
- [ ] Reduced-motion preference is respected by interface effects.
- [ ] New CSS does not change canvas sizing, touch behavior, or button hit areas unexpectedly.

## G. Deployment checks
- [ ] Static preview works from repository root.
- [ ] Relative CSS and asset URLs resolve on Vercel.
- [ ] No build command or framework is accidentally required.
- [ ] Production `main` is unchanged until feature branch review and merge approval.

## Test record

| Date | Branch/commit | Browser/device | Section | Result | Notes |
|---|---|---|---|---|---|
| | | | | Not run | |
