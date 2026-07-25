# Visibility.code

The geometry layer. Answers "what parts of Manaka (and which NPCs) are actually pointing at
the camera right now, and how much?"

Everything downstream — `ConditionRewards.ConditionVisibility`, the VIP focus meter, the
anonymity gauge — consumes the `viewCurrent` list this file produces.

`viewCurrent` itself is **declared in `FansChat.code`** (line 18), not here, along with the
`viewThreshold*` values this file reads. This file only writes to it.

---

## Module constants

| Name | Value | Meaning |
|---|---|---|
| `npcVisThreshold` | 0.85 | dot-product cutoff for "NPC is in frame" |
| `npcVisDistance` | 4 | metres; NPCs beyond this are ignored unless they see the player |
| `fovRadians` | 1.22 | 70° |
| `halfFov` | 0.61 | |
| `cosCenter` | 1.0 | unused |
| `cosEdge` | `Cos(halfFov)` | unused |

---

## `updateViewCurrent()`

The main entry point. Called from `FansChat.photoTake` (right before the snapshot) and from
`FansChat.mainLoop` roughly every `mainLoopPeriod` (0.1 s). Writes five fields and
publishes the list as the `FC.viewCurrent` global.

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
something signed to gate on. All orientation gates there now use `facing`; `front` is used
only where a 0..1 magnitude is wanted.

Each field uses the same inline remap: take the raw focus value, clamp to
`[inMin, inMax]`, and rescale to `[outMin, outMax]`. `face`, `body` and `crotch` are then
multiplied by a zoom modifier `(0.5 + (1 - normalisedCameraDistance))`, so a close-up is
worth up to 1.5× and a long shot 0.5×.

## Helper functions

### `CameraDistanceNormalized(targetPos)` → 0..1
Distance from `_state.Camera` to `targetPos`, remapped from the camera's usable range
(0.2 m .. 1.5 m) onto 0..1. Notes at the bottom of `FansChat.code` record the real limits:
max 1.5, min 0.2 third-person, 0.12 first-person.

### `ManakaDir()` / `CameraDir()` → Vector
Forward vectors, derived by rotating `(0,0,1)` by the respective quaternion.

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
"Is this NPC visible in the photo?" Early-returns 0 when the NPC neither sees the player
nor is within `npcVisDistance`. Otherwise dots the camera direction against the direction
to the NPC and returns 0 below `npcVisThreshold`.

Consumed by `ConditionRewards.NpcVis` and `ConditionRewards.ScoreSnapshotData`.

### `is_between(a, b, point, tolerance)` → Boolean
Point-on-segment test via parametric projection. Spawns a child thread `betweenMath` and
polls it through an `Output:` label.

---

## Notes / bugs / questions

### Fixed

- **`viewCurrent.front` was being used as a signed orientation test.** `front` is clamped to
  `0` when `facing <= viewThresholdFront`, so every downstream `front > -threshold` gate in
  `ConditionRewards.ConditionVisibility` passed regardless of which way Manaka was turned —
  the reported symptom "the front check passes even when she is not facing the camera".
  Fixed by publishing the raw `viewCurrent.facing` here and rewriting the five gates in
  `ConditionVisibility` to use it. See `ConditionRewards.md`.

### Confirmed bugs

- **`InFocus_NPC` returns `Max(1, dist/npcVisDistance)` (line 278).** This is `≥ 1`
  always, and *grows* with distance — so a distant NPC scores higher than a close one, and
  the minimum visible NPC contribution is 1.0 rather than a fraction. Almost certainly
  meant to be `Min(1, ...)` or `1 - dist/npcVisDistance`. This propagates: in
  `ConditionRewards.ConditionVisibility` the final line is `cVis *= npcVis.focus`, where
  `focus` is the **sum** across all NPCs — so `SubCondition_Vis_NPC` conditions get
  multiplied by ≥ 1 per visible NPC, with no upper bound. Two NPCs in frame roughly doubles
  the score of every NPC-tagged condition.

- **`is_between` always returns false (line 327).** The guard reads
  `if (0.0 <= t) || (t >= 1.0)` and sets `dist_sq = -20, _result = false`. `0.0 <= t` is
  true for every non-negative `t`, and the whole expression is true for every `t` except
  negatives — the intended test is `if (t < 0.0) || (t > 1.0)`. As written the function
  reports "point is not between A and B" for essentially all inputs.
  Currently only reached from a debug `Log` in `InFocus_NPC`, so no gameplay impact yet,
  but the README's "NPCs between Manaka and the camera" feature depends on it.

- **Unconditional debug logging in `InFocus_NPC` (lines 281 and 283).** Two `Log` calls run
  for every NPC in range, every scoring pass, *and* they invoke `is_between` (which spawns
  a thread) each time. This is the hottest path in the mod. Should be commented out like
  its neighbours.

### Suspicious / stale

- **The remap formula is wrong but currently harmless.** All five blocks compute
  `a = (outMax-outMin)*(v-inMin)`, `b = (inMax-inMin)+outMin`, `c = a/b`. The `+ outMin`
  belongs *outside* the division: `outMin + (outMax-outMin)*(v-inMin)/(inMax-inMin)`.
  Every call site passes `outMin = 0`, so it happens to be correct today. It will silently
  break the moment anyone sets a non-zero `outMin`.

- **`viewCurrent.side` line 37 is a no-op.** `Max(focusSide, 1-Abs(facing))` — both
  arguments are the same expression. It was presumably meant to be `Max` against something
  else, or just `= focusSide`.

- **The `crotch` gate uses the wrong threshold.** Line 88 reads
  `focusCrotch > viewThresholdCrotch && Abs(facing) > viewThresholdFront`. Using
  `viewThresholdFront` (0.33) rather than `viewThresholdCrotch` (0.8) for the facing half
  may be deliberate (crotch is visible from front *and* behind, hence `Abs`), but it is
  the only place a threshold is used for a different body part. Worth a comment either way.

- **`InFocus_NPC` line 260 comment/code mismatch.** The comment says "NPC looking away **or**
  outside of range" but the code is `if !npc.SeesPlayer && dist > npcVisDistance` — an AND.
  So an NPC that is 50 m away but happens to "see" the player still passes the gate.
  Which was intended?

- `cosCenter` and `cosEdge` are computed and never used — the FOV cone check they were for
  was presumably replaced by the raw dot-product thresholds.

- **`is_between`'s threading is unnecessary and fragile.** The whole body is pure
  arithmetic; wrapping it in `CreateThread("betweenMath")` + an `Output:` polling loop adds
  a frame of latency and a `_result` that is assigned in the child scope but read from the
  parent (`_result = thread.Output()`). The `dist_sq` sentinel values (-10 / -20) encode
  error states that the `Output:` label then re-interprets. If this ever gets used for
  real, it should be a plain synchronous function.

### Questions

- `viewCurrent.side` is set to `-1` on failure while the others use `0`. Deliberate
  sentinel, or an accident? `ConditionRewards` line 638 does `viewCurrent.side < 0.66`,
  which is trivially true when the value is -1 — so the futa side check currently passes
  whenever `side` failed its threshold. Is that the intent?
- Everything reads live `_state` / `viewCurrent` rather than the values stored in the
  snapshot. Scoring happens one or more frames after the shutter, so a fast camera move
  between `photoTake` and `scorePhoto` changes the score. Was per-photo capture of
  `viewCurrent` considered?
