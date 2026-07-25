# settings.code

Global-scope constants, evaluated once at mod load. No labels/functions — everything here
is a top-level variable in the mod's root scope, so every thread and function in every
`.code` file can read it via the scope chain.

> **This file is deprecated.** `meta.json` + `_settings.*` is the authority for anything a
> player can tune. Do not add new knobs here, and prefer `_settings.X` over the bare global
> at any call site you touch. What remains is the debug input, a few genuinely
> non-user-facing constants, and dead weight.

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
| `vip_requestScore` | 100 | *shadowed, dead* — all call sites now use `_settings.vip_requestScore` |
| `vip_requestPartMultiplier` | 1.2 | *shadowed, dead* — all call sites use `_settings.vip_requestPartMultiplier` |
| `vipRewardScale` | 1 | `VIP_Pool.generate_vip_request`, `apply_vip_current_result` — the only live constant here |
| `anonThreshold` | 0.3 | *shadowed, dead* — all call sites use `_settings.anonThreshold` |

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
- **Fixed: two sources of truth for the same knob.** `VIP_Pool.code` used to compute VIP
  rewards from the local `vip_requestScore = 100` while capping them with
  `_settings.vip_requestScore` (default **75**), so at Rank 0 every request paid exactly the
  cap. All `VIP_Pool.code` call sites now read `_settings.*`. The three shadowing constants
  are left in place only so any third-party `.code` file still referencing them keeps
  loading — **they no longer affect anything in this mod** and should be deleted once you're
  confident nothing external reads them.
- Aliases are captured **at load time**, so a mid-game settings change is not picked up by
  anything reading the alias. `_settings.*` reads are live. Worth standardising on one.
- **Question:** was the intent that `settings.code` be the "defaults for users without the
  settings menu" file? If so, the reads should be `if _settings.X != null` guarded rather
  than unconditional assignment.
