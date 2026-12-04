# Texture Motion Prediction Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Inserted frames predict/blend each draw's texture matrices with the draw's own weight, so scrolling and camera-driven textures stop juddering.

**Architecture:** Pure maths in `aurora-main/lib/gfx/texture_motion.hpp` (unit-tested). The interpolation recorder snapshots the used texture matrices; the seal writes predicted ones into each staged uniform copy at `positionOffset + (MaxPnMtx + i) * sizeof(Mat3x4)`. A runtime F10 checkbox toggles it through a new Aurora C API.

**Tech Stack:** C++20, GoogleTest (aurora `present_plan_tests`), ImGui (runtime settings overlay).

**Spec:** `docs/superpowers/specs/2026-12-04-texture-motion-prediction-design.md`

## Global Constraints
- No added latency; no real-frame fallback.
- Matrices use Aurora's `Mat3x4<float>` row layout: rows `m0, m1, m2` of `Vec4 {x, y, z, w}`, `w` = translation.
- Sudden-change threshold 0.5 per non-translation element; wrap reduction applies to rows 0 and 1 only, and only when the non-translation part is unchanged.
- Aurora branch `texture-motion` on top of `frame-pacing` (33696ad); WiiCompiled branch `low-latency-pacing`.

## Review Focus
1. A texture matrix that scrolls and wraps (0.95 → 0.05): must move forward, in Smooth and Responsive.
2. A texture swap (big jump in scale/rotation): must keep the current matrix, never smear.
3. Draws whose previous partner did not use the same texture matrix: must keep current.
4. Indexed (skinned) draws: texture prediction must use the palette partner (`previousProjectionEntry`).
5. Toggle off: output byte-identical to before this change.

---

### Task 1: Texture matrix maths

**Files:**
- Create: `aurora-main/lib/gfx/texture_motion.hpp`
- Test: `aurora-main/tests/present_plan_test.cpp`

**Interfaces:**
- Produces: `bool aurora::gfx::predict_texture_matrix(const float previous[12], const float current[12], float weight, float out[12]) noexcept` — returns false (and writes `current` to `out`) when the change is not steady motion. Row-major: `[r*4 + c]`, `c == 3` translation.

- [ ] **Step 1: Write failing tests** `TextureMotion.*`: scroll extrapolates (`prev w=0.1, cur w=0.2, weight 1.5 → 0.25`); blend (`weight 0.5 → 0.15`); wrap forward (`prev 0.95, cur 0.05, weight 1.5 → 0.1`, weight 0.5 → 1.0 or 0.0 equivalent: assert `fmod(out+1,1)` ≈ 0.0); no wrap when scale changes (`prev scale 1, cur 1.1` plus translation jump 0.9 → plain extrapolation); sudden change kept (`scale 1 → 2` returns false, out == current); NaN kept; weight 1 → exactly current.
- [ ] **Step 2: Run** `present_plan_tests --gtest_filter=TextureMotion.*` — Expected: compile failure (header missing).
- [ ] **Step 3: Implement** per spec.
- [ ] **Step 4: Run** — Expected: PASS.
- [ ] **Step 5: Commit** (aurora).

### Task 2: Record, seal, toggle, diagnostics (Aurora)

**Files:**
- Modify: `aurora-main/lib/gx/frame_interpolation.{hpp,cpp}`, `aurora-main/lib/gx/command_processor.cpp`, `aurora-main/include/aurora/gfx.h`, `aurora-main/lib/gfx/presentation.cpp` (C API), `aurora-main/tests/gx_test_stubs.cpp`

**Interfaces:**
- Consumes: Task 1.
- Produces: `void aurora_set_texture_motion_prediction(bool)`, `bool aurora_get_texture_motion_prediction()`; `AuroraFrameInterpolationDiagnostics::{textureMotionDraws, textureMotionKept}` (uint32, per sealed frame); `InterpolatedUniformLayout::{texMtxOffset, usedTexMtxMask}`.

- [ ] **Step 1:** `command_processor.cpp`: mask = bits `(tcg.mtx - GX_TEXMTX0) / 3` for `i < numTexGens` with `GX_TEXMTX0 <= mtx <= GX_TEXMTX9`; `texMtxOffset = positionOffset + MaxPnMtx * sizeof(Mat3x4<float>)`.
- [ ] **Step 2:** Snapshot stores `usedTexMtxMask` and the used matrices (`std::array<Mat3x4<float>, MaxTexMtx>` only when the mask is non-zero, pooled like indexed matrices is not needed: small fixed array behind `unique_ptr`).
- [ ] **Step 3:** Seal: after transforms, if enabled, for each bit in `current.mask & previous.mask` write `predict_texture_matrix` into `uniformData + texMtxOffset + i * 48`; count moving (`previous != current`) and kept.
- [ ] **Step 4:** Build aurora core/gx and all tests. Expected: build OK, all tests pass (known flake `RenderWorkerTest.SyncWaitsForPriorWork` excepted).
- [ ] **Step 5: Commit** (aurora), push `texture-motion`, point fork `low-latency-pacing` at it.

### Task 3: F10 checkbox, config, overlay line (WiiCompiled test branch)

**Files:**
- Modify: `runtime/include/runtime_config.h`, `runtime/src/settings_overlay.cpp`; bump `aurora-main`.

- [ ] **Step 1:** Config `video.predict_texture_motion` (default true); checkbox "Predict texture motion" under the frame-rate cap, disabled when pacing is Off; applied at startup.
- [ ] **Step 2:** Debug overlay interpolation section: `moving textures %u (kept still %u)`.
- [ ] **Step 3:** macOS-style per-file build of changed files; full tests.
- [ ] **Step 4: Commit**, push `low-latency-pacing`.
