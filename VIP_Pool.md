# VIP_Pool.code

The VIP request ("bounty") system, originally by *Nn312*. Generates a randomised
multi-condition challenge scaled to Manaka's Rank, displays it in a mission panel, shows a
live "camera focus" meter while she satisfies it, and pays out on the next photo.

State lives entirely in `_save` so requests persist across saves.

---

## Persistent state (`_save`)

| Field | Type | Meaning |
|---|---|---|
| `vip_request` | String | the condition string, e.g. `"[Exposed_Front,NearNPC,Action_Dogeza]"` |
| `vip_request_text` | String | player-facing description, parts joined with `" / "` |
| `vip_request_reward` | Number | RP payout |
| `vip_request_active` | Boolean | |
| `vip_request_area` | String | required stage, or `""` |
| `vip_request_area_text` | String | localised area name, or `""` |
| `vip_request_cosplaySet` | String | the `SubCondition_Set_*` part in the *current* request, if any, else `""` |
| `vip_cosplaySet_lock` | String | cosplay-consistency: set forced into the next few requests, or `""` |
| `vip_cosplaySet_remaining` | Number | how many more generations `vip_cosplaySet_lock` still applies to |

Module-level (not saved): `vipCondObj` — the compiled `Condition` for `vip_request`.
When there is no request it is set to `CreateCondition("[Exposed_All,Exposed_None]")`, a
deliberately impossible condition used as a null object.

---

## Lifecycle

```
FansChat.step1
  └─ refresh_vip_request()      roll for a new request if none is active
  └─ init_vip_system()          repair/normalise _save fields
  └─ update_vip_mp()            paint the mission panel

  [every frame]  vip_focus_meter listener
                   └─ ConditionVisibility(_save.vip_request) -> mp_focus gauge

FansChat.scorePhoto
  └─ apply_vip_current_result()
       ├─ vip_check_current()   condition true AND in the right stage?
       ├─ cVis > 0.5 ?          is it actually visible in frame?
       └─ AddCurrentEarnRP + clear_vip_request()

FansChat.denyRequest  (player pressed "Deny Request")
  └─ generate_vip_request() + sanitize_vip_request() + update_vip_mp()
```

---

## Functions

### `init_vip_system()`
Defensive normaliser, called at the top of nearly every other function here. Fills null
`_save` fields with defaults, clears the request if `vip_request` is not a String or is
`""` / `"null"`, and rebuilds `vipCondObj` from the saved string. The `"null"` string
checks suggest a past save-corruption bug where the value round-tripped as text.

### `sanitize_vip_request()` → Boolean
Thin wrapper: returns whether a usable request exists, clearing it if not.

### `has_valid_vip_request()` → Boolean
Cheap check — active flag set and `vip_request` not null/empty/`"null"`.

### `refresh_vip_request()` → Boolean
Called once per photo cycle from `step1`. Keeps an existing request; otherwise rolls
`Random() >= vipRequestChance` and either clears to "no request" or calls
`generate_vip_request()`. Falls back to a hardcoded `Exposed_Front` @ Residence request if
generation somehow produces nothing.

### `generate_vip_request()` → String
The interesting one. Builds condition pools, picks from them, and assembles a condition
string plus a reward.

**Pools by Rank** (each rank *adds* to the previous):

| Rank | title | added |
|---|---|---|
| 0 | | `Exposed_Front`; NearNPC / NPCArea / Peeing / Watched; anal plug; Crouching + 5 poses; Residence; 3 face options; Succubus + Tactical Maid sets; Futanari |
| >0 | Pervert | `Exposed_Hip`; vibrator / kuri rotor / tit rotor; switch-V and 5 dildo actions; HipShake, Tebura; Park |
| >1 | Kinky | Convenience; HandcuffsBack/Object, Ahegao, GanimataHip, GanimataWalk; Orgasm |
| >2 | Nympho | `Exposed_Upper`; anal beads; Mansion, StationFront; 7 more poses; Ninja set |
| >3 | Stranger | ShoppingMall, FashionShop; Shibari; 4 more poses |
| >4 | Flasher | `(Exposed_All,SubCondition_Vis_Naked)`; switch-P; pussy/anal pistons |
| >5 | Flash Fiend | `!Skill_Slow,!Skill_TimeStop`; Face_Kink |
| >6 | Apex Flasher | Exposed_Face; timed handcuffs, Dashing; `Detection>1`, Risk_Panting |

If `_state.Futanari`: adds futa piston and `Action_OnaniSikoru`.

**Hard mode** (`_settings.vip_requestHardMode` and Rank > 6) replaces the cosplay-set and
pose pools with a curated experimental list, forces `extra_count = 5`, and injects
`NPCArea`.

**Selection:** always one `expose_pool` entry, then `extra_count` more drawn from distinct
categories (`Risk`, `Gear`, `Pose`, `Face`, `Conflicting`, and possibly `CosplaySet`).
`CosplaySet` replaces the old `vip_requestAllowSets` boolean: it is added to the category
pool only when `_settings.vip_request_cosplaySet` (a 0–100 slider, default 15) is > 0, a
dice roll `Round(Random(_settings.vip_request_cosplaySet)) < _settings.vip_request_cosplaySet`
passes, Rank > 2, and no consistency lock is active. Categories are removed from the pool
as they are drawn, so each contributes at most once. (See Questions — the dice-roll maths
does not behave like a plain % chance.)

**Cosplay consistency:** if `vip_cosplaySet_remaining > 0` (and the cosplay slider is
> 0), the request skips the random `CosplaySet` draw and instead force-inserts
`vip_cosplaySet_lock` directly (like the hard-mode `NPCArea` insert — outside the
`extra_count` budget), then decrements the counter. If the random expose pick that
generation was `(Exposed_All,SubCondition_Vis_Naked)` it is swapped for
`SubCondition_Exposed_Any`, since a naked condition contradicts wearing a cosplay set.
The lock is armed by `apply_vip_current_result()` (see below) and self-clears once
`vip_cosplaySet_remaining` hits 0.

**Area:** only rolled if `_settings.vip_requestAreaChance > 0`. **The default is 0.0, and
that is deliberate** — the area mechanic works but is more annoying than fun, so it is
opt-in rather than opt-out. Everything downstream of it (`Area_*` strings, `get_area_text`,
the area half of `vip_check_current`) is therefore dormant in a default install; don't
mistake it for dead code. Guarded by `GetStageRankLimit(area)`.

**Reward:** `_settings.vip_requestScore * _settings.vip_requestPartMultiplier ^ min(partCount,4)`,
then a flat per-part bonus (+25 to +150 depending on the condition), then
`Min(_settings.vip_requestScore * (1 + Rank), Ceil(reward * vipRewardScale))`.
All of these read `_settings.*` — the same-named globals in `settings.code` are deprecated
and no longer consulted.

### `get_vip_part_text(part)` → String
Giant `if/elseif` chain mapping each poolable condition string to a `Tx.VIP_*` key. Falls
through to returning the raw condition string, so an unmapped pool entry shows the player
raw code rather than `Tx.VIP_Unknown` (which is commented out at line 257).

### `get_area_text(area)` → String
Stage id → `Tx.Area_*`. Covers all seven stages; falls back to the raw id.

### `get_vip_request_text()` → String
Assembles `"VIP Request: <parts> (Area this time: X) [RP +N]"`.

### `vip_check_current()` → Boolean
`vipCondObj.Check()` AND the area matches (if one was requested).

### `apply_vip_current_result()` → Boolean
Pays out. Requires `vip_check_current()`, `conVisible.Check()` (not invisible), and
`cVis > 0.5` where `cVis = Min(1, ConditionVisibility(_save.vip_request) * 1.5)`.
Applies abstract risk `(_state.Detection + _state.RpBonus)/2` if `useAbstractRisk`, scales
by `Max(0.5, cVis)`, adds to hype, awards RP. If the completed request carried a
`vip_request_cosplaySet`, arms the consistency lock (`vip_cosplaySet_lock` = that set,
`vip_cosplaySet_remaining` = `Random(Ceil(_settings.vip_request_cosplay_max/2), _settings.vip_request_cosplay_max)`
— 3–5 generations with the default max of 5) before clearing the request.

### `clear_vip_request()`
Resets the current-request `_save` fields (including `vip_request_cosplaySet`) and points
`vipCondObj` at the impossible null condition. Does **not** touch `vip_cosplaySet_lock` /
`vip_cosplaySet_remaining` — those persist across the "no request" gap so the lock survives
until it has been consumed by the armed number of generations.

### `vip_focus_meter` (listener)
Runs every frame while a request is active and Manaka is not fully clothed. Recomputes
`ConditionVisibility` and drives `mp_focus`.

---

## Notes / bugs / questions
- When an impossible condition combination requires an Expose_* condition, you can swap out the existing Expose_* condition for SubCondition_Exposed_Any. SubCondition_Exposed_Any is our custom condition defined elsewhere that always passes condition unless there is truly no Expose occuring in-game.

### Fixed

- **`vip_requestScore` shadowing.** Reward *calculation* read the bare `settings.code` global
  (**100**) while the cap read `_settings.vip_requestScore` (**default 75**). Since the cap is
  `_settings.vip_requestScore * (1 + Rank)`, at Rank 0 it sat *below* the minimum computed
  reward (100 × 1.2 = 120), so every Rank-0 request paid exactly 75 regardless of part count.
  All call sites in this file now read `_settings.*`; the `settings.code` constants are dead.
  See `settings.md`.
- **`reward = _settings.vip_requestScore vip_requestScore * (...)`** — a stray duplicate token
  in the `part_count == 2` and `== 3` branches, introduced while fixing the above. Two
  juxtaposed identifiers with no operator; whether CM2 rejects the line or silently mis-parses
  it, neither branch computed the intended reward.
- **`reward = 07`** → `0`. Leading zero, harmless (immediately overwritten) but it read as a typo.
- **`Tx.VIP_ShowingOffWithNpc` is now defined** in both locale files. The `elseif` at line 243
  that displays it is still unreachable — see below — but the string is no longer missing.

### Confirmed bugs

- **`extra_count = 4` is unreachable (lines 561–569).**
  ```
  r = Random(0,_state.Rank)
  if r > 6
      extra_count = 4
  if r > 4          <-- should be elseif
      extra_count = 3
  elseif r > 2
      extra_count = 2
  else
      extra_count = 1
  ```
  The second `if` is not an `elseif`, so any `r > 6` immediately falls into `r > 4` and is
  overwritten with 3. Requests can never have 5 parts outside hard mode — which also means
  the `part_count > 3` reward tier (`multiplier ^ 4`) is only ever hit in hard mode.

- **Two empty `if` bodies.** Line 32 (`if debugInput.IsPressed()` inside `vip_focus_meter`,
  immediately followed by a dedented `else` belonging to an outer `if`) and lines 549–551
  (`if _settings.vip_requestHardMode` inside the expose-pool pick, followed by blank lines).
  Both look like abandoned work — the second was presumably meant to force full nudity in
  hard mode. Whether CM2 accepts an empty block at all is worth checking; if it does not,
  this file may be failing to load in some configurations.

- **The focus-meter smoothing is discarded.** Lines 29–31:
  ```
  gauge = mp_focus.GetGaugeProgress()
  gauge = lerp(gauge, Max(0,cVis), 0.3)
  mp_focus.SetGaugeProgress( Max(0,cVis) )    <-- uses cVis, not gauge
  ```
  The lerped value is computed and thrown away, so the meter snaps instead of easing.

- **`mp_focus` is created twice.** Line 7 at file scope, then again at line 41 inside
  `if vipFocussing == null`. The first panel is orphaned but still alive.

- **Unreachable `elseif` at line 243.** Lines 241 and 243 test the identical string
  `"ShowingOff,SubCondition_Vis_NPC"`. The second branch (`Tx.VIP_ShowingOffWithNpc`) can
  never run. Fix is to make line 241 test the non-NPC form, or drop one of the two branches.

- **`+150` for `"IsDayTime"` at line 714** groups it with `SubCondition_Exposed_Face`
  ("Face Reveal — no anonymity!"). `"IsDayTime"` is not in any pool (only
  `"(InLight,IsDayTime)"` and `"!IsDayTime"` appear), so the branch is dead — but if it were
  ever added, daylight would be worth as much as a face reveal. Looks like a copy-paste slip.

### Score/setting inconsistencies
- **VIP hype gain is effectively zero.** Line 924:
  `fans_hype += scoreVis/vip_requestScore*_settings.fans_bumpScale`
  → at most `1/100 × 0.1 = 0.001`, against a hype target of `200 + Rank`. Completing a VIP
  request contributes nothing measurable to fan growth. Probably meant to be a multiply, or
  to use the reward rather than `scoreVis`.

- **`mp_focus` text is hardcoded and mixed-language.** Line 8 sets `"VIP摄像头焦距"`; line 28
  overwrites it with `"VIP Camera Focus"` on the first update. Neither is localised, so CN
  players see English once the meter appears. Should be a `Tx.*` key.

### Performance / robustness

- **`pool.Insert(...)` mutates the shared pool list** (lines 611, 618, 620, 631). `pool` is a
  reference to `risk_pool` / `pose_pool` / `conflicting_pool`, and those are rebuilt each
  call to `generate_vip_request`, so it is safe today. It would stop being safe the moment
  the pools become module-level constants.

- **Dead guards.** `pickedRisk <= 1` (line 602), `!pickedPose`, `!pickedConflicting` etc.
  can never fail, because line 599 removes the category from `category_pool` as soon as it
  is drawn. `pickedFace` is set but the `Face` branch has no guard while the others do —
  inconsistent, though equally moot.

- **Both `debugInput` (from `settings.code`) and `conNone` / `conVisible` (from
  `ConditionRewards.code`) are cross-file globals** relied on at file scope. Load order is
  arbitrary; these work only because they are dereferenced at listener-run time.

### Questions

- ~~The `todo/cosplay-consistency.md` note says "Adjust VIP 'cosplay' requests"~~ — done.
  `generate_vip_request()` now locks the same `SubCondition_Set_*` into the next
  `Random(Ceil(vip_request_cosplay_max/2), vip_request_cosplay_max)` generations after one
  is completed (`vip_cosplaySet_lock` / `_remaining`), and the
  `(Exposed_All,SubCondition_Vis_Naked)` vs. cosplay-set conflict from `impossible.md` is
  specifically guarded against while the lock is active (swapped for
  `SubCondition_Exposed_Any`). The
  same conflict can still occur on an *unlocked* random draw (expose pool and CosplaySet
  category both roll independently) — that per-pair case is still open, a general
  compatibility matrix / blacklist between pools is the fix if it matters.
- `HandcuffsObject` and `InOpenToilet` both carry the comment *"sometimes this is actually
  impossible to complete when combined with other conditions. Temporary disable until
  filtering added"* — but neither is actually disabled. Same underlying need.
- **The `vip_request_cosplaySet` dice roll does not work like a % slider.** Line 600–601:
  `roll_cs = Round(Random(_settings.vip_request_cosplaySet))`, then insert if
  `roll_cs < _settings.vip_request_cosplaySet`. If one-arg `Random(n)` is uniform on
  `[0, n]` (consistent with `Random(0,_state.Rank)` elsewhere), the roll passes with
  probability `(n − 0.5)/n` — 50% at 1, 75% at 2, ~97% at the default 15, ~99.5% at 100.
  So the slider is effectively binary: 0 = never, anything ≥ 1 ≈ almost always. Was the
  intent `Random(100) < chance` (or `Random() < chance/100`)?
- **Even a passed roll only makes `CosplaySet` *eligible*.** It is inserted as one category
  among six competing for `extra_count` draws, so the true chance of a cosplay request is
  the roll probability × the category-draw probability. Two layers of randomness sit
  between the slider and the outcome — worth deciding which one the slider is meant to
  control.
- **Setting the cosplay slider to 0 also suspends an armed lock** (the `> 0` check at line
  459 gates `cosplaySetLocked`, not just the random draw). `vip_cosplaySet_lock` /
  `_remaining` stay in the save, so the lock silently resumes if the slider is raised
  again. Intended, or should the lock be honoured/cleared independently of the slider?
