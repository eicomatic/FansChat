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
categories (`Risk`, `Gear`, `Pose`, `Face`, `Conflicting`, and `CosplaySet` if
`_settings.vip_requestAllowSets` and Rank > 2). Categories are removed from the pool as
they are drawn, so each contributes at most once.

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
by `Max(0.5, cVis)`, adds to hype, awards RP, clears the request.

### `clear_vip_request()`
Resets all six `_save` fields and points `vipCondObj` at the impossible null condition.

### `vip_focus_meter` (listener)
Runs every frame while a request is active and Manaka is not fully clothed. Recomputes
`ConditionVisibility` and drives `mp_focus`.

---

## Notes / bugs / questions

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
  never run — and `VIP_ShowingOffWithNpc` is not defined in either locale file anyway.

- **`+150` for `"IsDayTime"` at line 714** groups it with `SubCondition_Exposed_Face`
  ("Face Reveal — no anonymity!"). `"IsDayTime"` is not in any pool (only
  `"(InLight,IsDayTime)"` and `"!IsDayTime"` appear), so the branch is dead — but if it were
  ever added, daylight would be worth as much as a face reveal. Looks like a copy-paste slip.

- **`reward = 07` at line 690.** Leading zero. Immediately overwritten, so harmless, but
  it reads like a typo for `0`.

### Score/setting inconsistencies

- **`vip_requestScore` is read from two different places.** Reward *calculation* (lines 694–700)
  and the `apply_vip_current_result` fallback (line 915) use the bare global from
  `settings.code` (**100**). The reward *cap* (line 785) and the `generate_vip_request`
  null-guard (line 767) use `_settings.vip_requestScore` (**default 75**). Since the cap is
  `_settings.vip_requestScore * (1 + Rank)`, at Rank 0 the cap (75) is *below* the minimum
  computed reward (100 × 1.2 = 120), so every Rank-0 request pays exactly 75. See
  `settings.md`.

- **`vipRequestChance` is captured at load time** (line 363, `= _settings.vip_RequestChance`).
  Changing the slider mid-game has no effect until reload. Everything else in this file
  reads `_settings.` live.

- **VIP hype gain is effectively zero.** Line 924:
  `fans_hype += scoreVis/vip_requestScore*_settings.fans_bumpScale`
  → at most `1/100 × 0.1 = 0.001`, against a hype target of `200 + Rank`. Completing a VIP
  request contributes nothing measurable to fan growth. Probably meant to be a multiply, or
  to use the reward rather than `scoreVis`.

- **`mp_focus` text is hardcoded and mixed-language.** Line 8 sets `"VIP摄像头焦距"`; line 28
  overwrites it with `"VIP Camera Focus"` on the first update. Neither is localised, so CN
  players see English once the meter appears. Should be a `Tx.*` key.

### Performance / robustness

- **`vipCondObj` is rebuilt on every failed check.** Line 871:
  `if vipCondObj.Check() == false: vipCondObj = CreateCondition(vipcond)` — with the comment
  *"There is a strange bug with the condition. I hope this helps"*. `vip_check_current` runs
  from `apply_vip_current_result` (once per photo), so this is not per-frame, but the CM2
  docs explicitly say *"Avoid creating conditions in listeners"*. **What was the original
  bug?** Worth tracking down rather than papering over — the same "recreate it" pattern
  appears in `init_vip_system` and `refresh_vip_request`.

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

- The `todo/cosplay-consistency.md` note says "Adjust VIP 'cosplay' requests" and
  `impossible.md` lists three known-impossible combinations (`sitting + spread leg`,
  `eyemask twice`, `fully exposed + cosplay request`). The last one is structural: a
  `SubCondition_Set_*` requires wearing a full outfit, which contradicts
  `(Exposed_All,SubCondition_Vis_Naked)` from the expose pool. Nothing filters this —
  is a compatibility matrix between pools the plan, or a per-pair blacklist?
- `HandcuffsObject` and `InOpenToilet` both carry the comment *"sometimes this is actually
  impossible to complete when combined with other conditions. Temporary disable until
  filtering added"* — but neither is actually disabled. Same underlying need.
- `_settings.vip_requestAreaChance` defaults to **0.0**, which disables the whole area
  mechanic including all the `Area_*` strings and the `(Area this time: X)` display. Is that
  a deliberate soft-disable of a feature that was too punishing, or an accidental default?
- `meta.json` has a label *"% VIP requests a cosplay change"* with no setting above it —
  it dangles after `vip_requestAllowSets`. Was there meant to be a
  `vip_requestCosplayChance` slider?
