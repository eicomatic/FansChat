# settings.code

Global-scope constants, evaluated once at mod load. No labels/functions — everything here
is a top-level variable in the mod's root scope, so every thread and function in every
`.code` file can read it via the scope chain.

## Contents

### Input objects
| Name | Value | Used by |
|---|---|---|
| `debugInput` | `CreateInput("<Keyboard>/p")` | `FansChat.debugloop`, `VIP_Pool.vip_focus_meter` |
| `photoInput` | commented out (`<Keyboard>/b`) | — superseded by `key1` (built from `_settings.key1`) in FansChat.code |

### Tuning constants
| Name | Value | Read by |
|---|---|---|
| `fansBump` | 1 | **nobody** |
| `scorevips` | 0.0 | **nobody** |
| `vipsBumpChance` | 0.5 | **nobody** |
| `scorePerVip` | 1 | **nobody** |
| `vip_requestScore` | 100 | `VIP_Pool.generate_vip_request`, `VIP_Pool.apply_vip_current_result` |
| `vip_requestPartMultiplier` | 1.2 | *shadowed* — all call sites use `_settings.vip_requestPartMultiplier` |
| `vipRewardScale` | 1 | `VIP_Pool.generate_vip_request`, `apply_vip_current_result` |
| `anonThreshold` | 0.3 | *shadowed* — all call sites use `_settings.anonThreshold` |

### Backwards-compatibility aliases
These mirror `_settings.*` into bare globals so older code that predates the settings menu
still works:

```
conditionScoreScale, anonRefusal, lowAnonTriggerChance, photoCooldown, useAbstractRisk
```

Only `useAbstractRisk` and `lowAnonTriggerChance` are actually consumed through the alias;
the rest are read via `_settings.` at their call sites.

## Notes / bugs / questions

- **Dead constants.** `fansBump`, `scorevips`, `vipsBumpChance`, `scorePerVip` are never
  read anywhere in the project. Either they are leftovers from an older scoring model or
  they were meant to be wired into `scorePhoto`. Safe to delete unless you remember what
  they were for.
- **Two sources of truth for the same knob.** `vip_requestScore = 100` here, but
  `meta.json` defines `vip_requestScore` with default **75**. `VIP_Pool.code` uses the
  local `100` when *computing* the reward (`generate_vip_request`, line ~694) and
  `_settings.vip_requestScore` (75 by default) when *capping* it (line ~785). Same split
  in `apply_vip_current_result` (local at line ~915). This is almost certainly not
  intentional — the cap can be lower than the base for a 1-part request.
  Same shadowing problem for `vip_requestPartMultiplier` (1.2 here vs 1.3 default in
  meta.json) and `anonThreshold` (0.3 here vs a 0–2 slider in meta.json).
- Aliases are captured **at load time**, so a mid-game settings change is not picked up by
  anything reading the alias. `_settings.*` reads are live. Worth standardising on one.
- **Question:** was the intent that `settings.code` be the "defaults for users without the
  settings menu" file? If so, the reads should be `if _settings.X != null` guarded rather
  than unconditional assignment.
