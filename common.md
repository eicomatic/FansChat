# common.code

Shared helpers. Three distinct provenances, all merged into one file:

1. `UnequipToys` — FansChat original
2. Mission-listener boilerplate shipped with CustomMissions v2
3. Vector / quaternion / NPC-rotation maths borrowed from the *Hunted* and *Police Hunt*
   mods (credited in the file)

Everything is a top-level label, so it is callable from anywhere as `name(...)`.

---

## FansChat helpers

### `UnequipToys()`
Removes every adult toy in one call:
`AnalPlug, Vibrator, EyeMask, Handcuff, KeyHandcuff, TimerHandcuff, TitRotor, KuriRotor,
PistonFuta, PistonAnal, PistonPussy`.

Returns nothing. **Currently called by nothing in this project** — presumably a utility for
mission authors or for a reset path that was never wired up.

---

## CustomMissions v2 mission-listener boilerplate

These are the stock listener bodies from the CM2 examples. None of them are used by
FansChat; they are here so mission-style code can be dropped in. They expect the caller's
scope to supply `zone`, `condition`, `missionpanel`, `thread`, `nextcheckpoint`, and
optionally `nextparameters` / `reset` / `maxduration` / `panelmode`.

### `generic_listener`
Standard "stand in the zone and satisfy a condition for N seconds" listener.

`panelmode` controls panel visibility:

| value | behaviour |
|---|---|
| 0 | never change visibility |
| 1 | show when inside the zone **and** condition met |
| 2 | show whenever inside the zone |

Colours the zone green while progressing, yellow while inside-but-failing, orange while
outside. On completion calls `thread.Goto(nextcheckpoint, lastzone = zone, ...)`.

### `generic_travellistener`
"Go from `lastzone` to `zone` without breaking `condition`." Tracks a `violated` flag,
swaps which zone is visible/red, and drives the panel gauge from the ratio of distance
travelled.

### `wait_listener`
Accumulates `_timediff` into `time`; jumps to `nextcheckpoint` once `time > duration`.

### `scene_changed`
Jumps to `nextcheckpoint` on `_stagechanged`.

> **Indentation bug:** `scene_changed:` (line 82) is indented one tab, which nests it
> *inside* `wait_listener`. It is therefore a sub-label of `wait_listener`, not a top-level
> function, and `scene_changed()` from elsewhere will not resolve. Unused, so harmless
> today.

---

## Vector / geometry (from Hunted)

### `SqrDistance(a, b)` → Number
Squared Euclidean distance between two objects with `.x/.y/.z`. Positional args only.

### `Normalize(v)` → Vector
Unit vector. Returns `v` unchanged if `|v| < 0.0001`.

### `get_last_seen_direction(player_pos, player_last_pos, npc_pos)` → Vector
Normalised movement direction of the player. Falls back to "direction from NPC to player"
when the player has moved less than 0.01 units.

### `contains(list, id)` → Boolean
Linear search. From *Police Hunt / NSFW*.

### `lerp(x, y, a)` → Number
Standard linear interpolation. Positional args only.

---

## Angle / quaternion maths

`PI = 3.14159` is a module-level global here.

### `atan2(y, x)` → Number (radians)
Accepts named (`y=`, `x=`) or positional args. Full four-quadrant arctangent; returns 0 for
the undefined `(0,0)` case.

### `yaw_from_quat(q)` → Number (degrees)
Extracts Y-axis rotation from a quaternion with fields `ry`/`rw`.
**Logs unconditionally on every call** (`Log("FC.Common : yaw_from_quat ...")`) — this is
called from `rotate_towards`, so it spams the console once per frame per rotating NPC.

### `clamp_angle(a)` → Number
Wraps to `[-180, 180]` using `while` loops.

### `slerp_angle(a0, a1, t)` → Number
Shortest-arc interpolation between two degree angles.

### `quat_from_yaw(angle_deg)` → Quaternion

### `slerp_yaw_quat(q, target_angle_deg, t)` → Quaternion
Compose of the three above.

### `yaw_from_direction(dir)` → Number (degrees)
`atan2(dir.x, dir.z)` converted to degrees.

### `rotate_to_face(npc, npcB_position, t)` → Boolean
Turns `npc` toward a world position. Delegates to `rotate_towards`.

### `rotate_towards(npc, look_target, ignore_last_turn)` → Boolean
Rotates by at most `maxTurn = 5` degrees per frame. Returns `true` once aligned.

---

## Notes / bugs / questions

- **`rotate_towards` reads a position as a quaternion.** Line 232 does
  `current = yaw_from_quat(npc.GetPosition())`. `GetPosition()` returns a position record;
  it happens to carry `rx/ry/rz/rw` fields in this engine, so it works, but the call reads
  as a mistake and would break if the record shape ever changes.
- **`rotate_towards` guard is suspicious.** Line 250:
  `if (!_result) || (ignore_last_turn != true) && (angle < 1)`.
  With CM2's precedence (`&&` binds tighter than `||`) this is
  `(!_result) || ((ignore_last_turn != true) && (angle < 1))`. The `angle < 1` term means
  the "final snap" only happens when the target yaw is under 1 degree, so an NPC asked to
  face e.g. 90° will stop ~5° short forever and `rotate_to_face` (which passes
  `ignore_last_turn=true`) never gets its final alignment. The `#janky, but best so far`
  comment suggests this is known. **Question: is any of this rotation code actually reached
  in FansChat?** Nothing in this repo calls `rotate_to_face` / `rotate_towards`, so it may
  be dead weight inherited from Hunted.
- **`t` is unused in `rotate_to_face`.** It is read from `_args[2]` and then never passed on.
- `Normalize`, `contains`, `lerp`, `SqrDistance` all read positional `_args` only and will
  fail silently (null) if called with named parameters. `atan2`, `yaw_from_quat`,
  `slerp_yaw_quat` accept both. Worth standardising.
- `SqrDistance` and `get_last_seen_direction` are never called in this project.
