# Texture motion prediction (Smooth/Responsive) — short design

## Why
Inserted frames predict (Responsive) or blend (Smooth) each draw's position, normal and projection
matrices, but keep its texture matrices from the real frame. Scrolling textures (escalator steps,
flowing water, conveyors) and camera-driven texture matrices therefore freeze for the inserted frames
and jump at each real frame: judder at 60 Hz while everything else moves at the cap rate. Seen at
Coconut Mall's escalators and suspected for Wii U Sunshine Airport's ocean.

## Goals / non-goals
- Goal: texture matrices follow the same per-draw weight as the draw's transforms, so scrolling and
  camera-driven textures move smoothly in inserted frames. Works for every track (base game and
  Retro Rewind) with no per-object patches.
- Goal: no added latency, and no falling back to real-frame timing.
- Non-goal (for now): post-transform (dual texgen) matrices and indirect texture matrices. Add them
  only if something still judders.
- Anti-goal: a texture that swaps or jumps (not steady motion) must not smear or overshoot.

## Approaches
1. **Predict texture matrices in Aurora (chosen).** Generic; covers every track and texture.
2. Patch individual game objects. Needs reverse engineering per object; misses custom tracks.
3. Stop predicting draws with moving textures. Rejected by the user: keeps the judder's cause and
   gives up smoothness on those objects.

## Design
- Texture matrices live in the draw's staged uniform block, right after the 10 position matrices
  (`postex_mtx[10 + i]`). A draw's used texture matrices come from its texgens
  (`GX_TEXMTX0..9`).
- At record time, the snapshot keeps the used texture matrices and a mask.
- At seal time, each inserted copy writes, for every used matrix the previous partner also used:
  `predict_texture_matrix(previous, current, weight)` — the same partner (`previousProjectionEntry`)
  and weight as the draw's transforms.
- Maths (pure, unit-tested, `lib/gfx/texture_motion.hpp`):
  - `previous + (current - previous) * weight` (weight < 1 blends, > 1 predicts).
  - Wraparound: when the non-translation part is unchanged (a pure scroll), the translation change
    of the two texture rows is reduced by whole repeats (`delta - round(delta)`), so a scroll that
    wrapped from 0.95 to 0.05 moves forward by 0.1 instead of back by 0.9.
  - Sudden change: if any non-translation element changes by more than 0.5, or anything is
    non-finite, the current matrix is kept.
- F10: "Predict texture motion" checkbox (saved, on by default) under the frame pacing options.
  Aurora API `aurora_set_texture_motion_prediction(bool)`.
- Debug overlay: per frame, how many draws had moving texture matrices and how many were kept still
  by the sudden-change rule.

## Left to the builder
Exact placement of the overlay line; diagnostics naming.
