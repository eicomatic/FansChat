# Visibility.code

The geometry layer. Answers "what parts of Manaka (and which NPCs) are actually pointing at
the camera right now, and how much?"

Everything downstream — `ConditionRewards.ConditionVisibility`, the VIP focus meter, the
anonymity gauge — consumes the `viewCurrent` list this file produces.

`viewCurrent` itself is **declared in `FansChat.code`** (line 18, all fields initialised to
`-1.0`), not here, along with the `viewThreshold*` values this file reads. This file only
writes to it.

---

## Module constants

| Name | Value | Meaning |
|---|---|---|
| `npcFocusThreshold` | 0.7 | intended cutoff for "NPC is in frame" — **the only use is commented out** (line 282) |
| `npcVisDistance` | 8 | metres; doubles as the divisor of the distance factor in `InFocus_NPC` |
| `fovRadians` | 1.22 | 70° |
| `halfFov` | 0.61 | |
| `cosCenter` | 1.0 | unused |
| `cosEdge` | `Cos(halfFov)` | unused |

Thresholds live in `FansChat.code` lines 12–17: `side` 0.33, `front` 0.33, `face` 0.8,
`body` 0.5, `crotch` 0.8, plus the `viewThresholds` list that `ConditionRewards` reads.

---

## `updateViewCurrent()`

The main entry point. Called from `FansChat.code:244` (the photo path, right before the
snapshot) and `FansChat.code:705` (the main loop, every `mainLoopPeriod` = 0.1 s, or on
`_stagechanged`). Writes six fields and publishes the list as the `FC.viewCurrent` global.

| field | meaning | value when failing its threshold |
|---|---|---|
| `viewCurrent.facing` | **raw** orientation, -1..1. `+1` = facing straight at camera, `0` = side-on, `-1` = facing straight away | n/a — never clamped |
| `viewCurrent.front` | how directly Manaka faces the camera, remapped focus rating **0..1** | `0` |
| `viewCurrent.side` | how side-on she is | `-1` |
| `viewCurrent.face` | head in frame, scaled by facing and zoom | `0` |
| `viewCurrent.body` | torso in frame, scaled by zoom | `0` |
| `viewCurrent.crotch` | crotch in frame, scaled by facing and zoom | `0` |

### `facing` vs `front` — read this before touching either

These are **not** interchangeable, and conflating them was the cause of the "front condition
always passes" bug.

- `facing` is the raw signed value. It is the only field that can answer *which way is she
  turned*.
- `front` is a **focus rating**: it is `0` whenever `facing <= viewThresholdFront`, and
  otherwise the remap of `facing` onto 0..1. Because it is floored at 0, **any test of the
  form `front > -something` is unconditionally true**, and any test of the form
  `Min(0, front)` is unconditionally `0`.

`viewCurrent.facing` was added specifically so `ConditionRewards.ConditionVisibility` has
something signed to gate on. Every directional gate there uses `facing`; `front` appears
only as a 0..1 magnitude in the score, or as a "facing at all" test via `front > 0`.

**A threshold measured on `facing` can never be compared against `front`** — they are
different scales, and `front` cannot represent a negative angle at all. See the
`ConditionRewards.code:578` note below.

Each field uses the same inline remap: take the raw focus value, clamp to
`[inMin, inMax]`, and rescale to `[outMin, outMax]`. `face`, `body` and `crotch` are then
multiplied by a zoom modifier `(0.5 + (1 - normalisedCameraDistance))`, so a close-up is
worth up to 1.5× and a long shot 0.5×. `face` and `crotch` additionally use a *variable*
`outMax` (`Max(0, facing)` and `Abs(facing)` respectively), so turning away shrinks their
ceiling as well as gating them.

## Helper functions

### `CameraDistanceNormalized(targetPos)` → 0..1
Distance from `_state.Camera` to `targetPos`, remapped from the camera's usable range
(0.2 m .. 1.5 m) onto 0..1. Notes at the bottom of `FansChat.code` record the real limits:
max 1.5, min 0.2 third-person, 0.12 first-person.

### `ManakaDir()` / `CameraDir()` → Vector
Forward vectors, derived by rotating `(0,0,1)` by the respective quaternion. Neither is
called — `ManakaDotCamera`, `InFocus_*` etc. all inline the same two lines.

### `InFocus_Head()` / `InFocus_Body()` / `InFocus_Crotch()` → 0..1
Dot product between the camera's forward vector and the direction from the camera to
`_state.CameraTarget.Face` / `.Body` / `.Crotch`. Clamped at 0. 1.0 means dead-centre
frame.

### `ManakaDotCamera()` → -1..1
Dot of Manaka's forward vector with the camera's forward vector.
**Negative means she is facing the camera.** `updateViewCurrent` multiplies by -1 once, and
stores the result as `viewCurrent.facing` (so `+1` = facing the camera). **Prefer
`viewCurrent.facing` over calling this directly** — the double negative is where the sign
bugs came from.

### `NpcDotCamera(npc [, cam])` → -1..1
Same idea for an NPC. Accepts named or positional args; `cam` defaults to `_state.Camera`.
**Not called anywhere.**

### `InFocus_NPC(npc [, cam])` → Number
"Is this NPC visible in the photo?" In order:

1. `focus = 0` when `!_state.NearNPC && (!npc.SeesPlayer || dist > npcVisDistance)` — i.e.
   an NPC is only skipped when the player is not flagged near anyone *and* that NPC either
   cannot see the player or is out of range. `_state.NearNPC` acts as a blanket override.
2. Otherwise dot the camera direction against the direction to the NPC (+1.5 m Y offset for
   height), clamped at 0.
3. If `focus > 0.25`, call `is_between(manPos, camPos, npcPos, 0.5)` and add `0.5` when the
   NPC is standing between Manaka and the camera.
4. Multiply by `1 - Min(1, dist / npcVisDistance)` — linear falloff, 1.0 at the camera down
   to exactly 0 at `npcVisDistance` and beyond.
5. Clamp to 0..1 (line 286), which also caps the `is_between` bump.

Note the two cutoffs interact: step 1 lets a distant NPC through whenever it `SeesPlayer`
(or whenever `_state.NearNPC`), but step 4 then scores it exactly 0 past `npcVisDistance`.

Consumed by `ConditionRewards.NpcVis` and `ConditionRewards.ScoreSnapshotData`.

### `is_between(a, b, point, tolerance)` → Boolean
Point-on-segment test via parametric projection. Now a **plain synchronous function** — the
old `CreateThread("betweenMath")` + `Output:` polling version is gone, along with the
`dist_sq` sentinel values' only consumer. Positional args only (`_args[0..3]`).

---

## Notes / bugs / questions

### Fixed

- **`viewCurrent.front` was being used as a signed orientation test.** `front` is clamped to
  `0` when `facing <= viewThresholdFront`, so `front > -threshold` gates in
  `ConditionRewards.ConditionVisibility` passed regardless of which way Manaka was turned.
  Fixed by publishing the raw `viewCurrent.facing` here and rewriting every orientation gate
  in `ConditionVisibility` to use it. `front` survives in those blocks only as a magnitude
  fed into the `vis` calculation.

- **`is_between` always returned false.** The range guard now reads
  `if (t < 0.0) || (t > 1.0)`. The old `if (0.0 <= t) || (t >= 1.0)` was true for every
  non-negative `t`. The `ab_dot_ab == 0` branch also fell through into the divide; it now
  resets `ab_dot_ab = 1` after setting `out = false`.

- **`is_between`'s threading.** Removed. The body is pure arithmetic and now runs inline,
  so there is no longer a frame of latency or a cross-scope `_result`.

- **`InFocus_NPC` comment/code mismatch.** The range test is now
  `(!npc.SeesPlayer || dist > npcVisDistance)`, an OR, matching the log message.

- **`ConditionRewards.code:578` gated the `_Front` block on `front`.** Fixed: it reads
  `if viewCurrent.facing > modifiedFacingThreshold` again. Kept on record because it is the
  clearest example of why the two fields are not interchangeable.

  `modifiedFacingThreshold` (`viewThresholds.front - cAngleBonus`, CR:526) is built to slide
  below 0 so a high visibility bonus lets side-on and rear shots through. Only `facing` has
  any resolution down there. `front` is hard-zeroed at Visibility.code:34 for every shot
  below `viewThresholdFront`, so gating on `front` left no graded middle: it jumped from
  "requires `facing > 0.55`" — the threshold double-remapped, since 0.33 is measured on raw
  `facing` while `front` has already been rescaled out of `[0.33, 1]` — straight to
  unconditionally true the moment the bonus drove the threshold to 0 or below. That also
  made the `cNotVis += visPenalty` branch at CR:589-591 unreachable. Both behave correctly
  now.

  Corollary: a threshold measured on `facing` can only ever be compared against `facing`.
  If a gate wants "is she facing the camera at all" and no angle relaxation, the test is
  `front > 0`, not a threshold comparison.

- **The distance factor in `InFocus_NPC` was inverted.** Now
  `focus *= 1-Min(1, dist/npcVisDistance)` (line 278). The old
  `Min(1, dist/npcVisDistance)` *rewarded* distance — an NPC 1 m away was scaled by 0.125,
  one at 8 m or beyond by 1.0 — the opposite of the "minimise geometry cheating or
  photo-sniping" comment above it.

- **`InFocus_NPC` can no longer return a non-number.** The out-of-range branch is a plain
  `else` and falls through to `_result = focus`. It used to `return` before line 287's
  assignment, handing callers null instead of 0.

- **The `is_between` bonus is no longer unbounded.** Line 286 `focus = Min(1,Max(0,focus))`
  clamps after the `focus += 0.5` bump and the distance factor.

- **`viewCurrent.side` line 38 was a no-op.** Fixed: `viewCurrent.side = focusSide`. It read
  `Max(focusSide, 1-Abs(facing))`, and `focusSide` is defined as `1-Abs(facing)` on line 36,
  so both arguments were the same expression.

- **The `face` block's orientation gate looked hardcoded.** Line 43's `facing > 0` is a bare
  literal rather than `viewThresholdFront`, so `face` passes side-on where `crotch` demands
  0.33. Deliberate, and now commented in place: the head wants a wider arc than the facing
  threshold allows, and no `Abs()` since it is only visible from the front.

### Confirmed bugs

None outstanding.

### Suspicious / stale

- **The remap formula is wrong but currently harmless.** All five blocks compute
  `a = (outMax-outMin)*(v-inMin)`, `b = (inMax-inMin)+outMin`, `c = a/b`. The `+ outMin`
  belongs *outside* the division: `outMin + (outMax-outMin)*(v-inMin)/(inMax-inMin)`.
  Every call site passes `outMin = 0`, so it happens to be correct today. It will silently
  break the moment anyone sets a non-zero `outMin`.

- **`viewThresholdFront` is misnamed.** The thresholds are two different kinds wearing
  body-part names. `viewThresholdFace` / `Body` / `Crotch` are *framing* cutoffs, measured on
  the `InFocus_*()` dot products. `viewThresholdFront` and `viewThresholdSide` are
  *orientation* cutoffs, measured on `facing`. `viewThresholdFront` is the only minimum-angle
  value in the codebase, so line 89's
  `focusCrotch > viewThresholdCrotch && Abs(facing) > viewThresholdFront` is correct —
  framing threshold on the framing term, orientation threshold on the orientation term — but
  it reads like copy-paste from the `front` block. Renaming it `viewThresholdFacing` would
  remove the confusion. (Substituting `viewThresholdCrotch` there would be the actual bug:
  0.8 on `Abs(facing)` would demand near-square-on front or rear and discard the oblique
  range that `Abs()` and `outMax=Abs(facing)` exist to grade.)

- **`npcFocusThreshold` is dead.** Its only use (lines 281-282, the "disqualify npcs at edge
  of frame" cutoff) is commented out, so `InFocus_NPC` still returns small non-zero values
  for NPCs barely in frame. Either restore the cutoff or delete the constant.

- `cosCenter` and `cosEdge` are computed and never used — the FOV cone check they were for
  was presumably replaced by the raw dot-product thresholds.

- **`ManakaDir` / `CameraDir` / `NpcDotCamera` have no callers.** Their bodies are duplicated
  inline in `ManakaDotCamera`, `InFocus_Head`, `InFocus_Body`, `InFocus_Crotch` and
  `InFocus_NPC`. Five copies of the camera-quaternion-to-forward-vector lines.

- **`InFocus_NPC` logs unconditionally.** Lines 258, 274 and 285 use bare `Log(...)`, not a
  commented-out `#Log`, and they run once per NPC per evaluation. Everything else in this
  file is commented out. Likely leftover debugging.

- **`is_between`'s 0.5 m tolerance is generous.** `InFocus_NPC` line 272 passes
  `tolerance = 0.5`, tested against a squared distance to the Manaka↔camera segment. Any
  NPC within half a metre of that line counts as blocking it, regardless of how far along
  the segment they stand. Fine for the `+0.5` nudge it feeds; worth knowing before reusing
  `is_between` for anything stricter.

- **The `is_between` bonus is unbounded.** `focus += 0.5` is applied after the 0..1 clamp,
  so `focus` can reach 1.5 before the distance factor. Downstream consumers that assume
  0..1 should be checked.

### Questions

- `viewCurrent.side` is set to `-1` on failure while the others use `0`. Deliberate
  sentinel, or an accident? `ConditionRewards.code:650` does `viewCurrent.side < 0.66`,
  which is trivially true when the value is -1 — so the futa side check currently passes
  whenever `side` failed its threshold. Is that the intent?
- `_state.NearNPC` in the `InFocus_NPC` guard bypasses both the sight and the distance
  test for *every* NPC, not just the nearby one. Intended, or should it only relax the
  `SeesPlayer` half?
- Everything reads live `_state` / `viewCurrent` rather than the values stored in the
  snapshot. Scoring happens one or more frames after the shutter, so a fast camera move
  between `photoTake` and `scorePhoto` changes the score. Was per-photo capture of
  `viewCurrent` considered?
