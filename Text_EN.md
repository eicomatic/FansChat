# Text_EN.code

English localisation. One thread label, `Locale_EN`, whose body assigns ~120 string keys
onto a List called `Loc`, then exposes it through an `Output:` sub-label.

`Text_CN.code` is the exact structural twin (`Locale_CN`). See `Text_CN.md`.

---

## Usage

`FansChat.load` picks a locale thread from the settings booleans and pulls the list out:

```
if _settings.CN
    locale = CreateThread("Locale_CN")
elseif _settings.EN
    locale = CreateThread("Locale_EN")
else
    locale = CreateThread("Locale_EN")
Tx = locale.Output()
Global("FC.Tx", Tx)
```

Every other file reaches the strings with `Tx = Global("FC.Tx")` at the top of the
function, then `Tx.<Key>`.

### `Output:`
Sets the `FC.Tx` global if it is still null, and returns `Loc`. Note this makes *whichever
locale thread runs first* the winner if both are somehow created — the explicit
`Global("FC.Tx", Tx)` in `load` is what actually decides.

---

## Key groups

| Prefix | Count | Consumed by |
|---|---|---|
| `FansChat_Button_*` | 2 | `FansChat.waitForCooldown` — the two chat buttons |
| `FansChat_VIP_*` | 2 | `FansChat.update_vip_mp`, `FansChat.scorePhoto` |
| `FansChat_FansPrefix`, `_RP_Suffix`, `_NewFans_Suffix`, `_BestPrefix`, `_BestSuffix` | 5 | `FansChat.step1`, `FansChat.scorePhoto` |
| `FansChat_LowAnonDanger_1..5` | 5 | `get_fanschat_risky_message_list` |
| `FansChat_PhotoInRiskZone_1..3` | 3 | `get_fanschat_risk_zone_message_list` |
| `FansChat_RefuseFace`, `_HomeWarning` | 2 | `FansChat.refusePhoto`, `homeWarning` |
| `FansChat_NormalPrefix_0..5` / `NormalSuffix_0..5` | 12 | `get_fanschat_normal_prefix_list` / `_suffix_list` |
| `FansChat_VIPPrefix_0..5` / `VIPSuffix_0..5` | 12 | `get_fanschat_vip_prefix_list` / `_suffix_list` |
| `VIP_*` | ~90 | `VIP_Pool.get_vip_part_text` — one per requestable condition |
| `Area_*` | 7 | `VIP_Pool.get_area_text` |
| `Hunter_Area_*` | 5 | `Hunter_chat.get_hunter_area_text` |
| `Hunter_Prefix_L1/L2/L3_0..4` | 15 | `Hunter_chat.get_hunter_prefix_list` — **currently bypassed** |
| `Hunter_Suffix_L1/L2/L3_0..2` | 9 | `Hunter_chat.get_hunter_suffix_list` — **currently bypassed** |
| `Hunter_Route_0..3` | 4 | `Hunter_chat.get_hunter_route_msg_list` |
| `Hunter_Lost`, `Hunter_ArrivedNear` | 2 | referenced only in commented-out code |

---

## Notes / bugs / questions

### Key coverage — currently clean, and worth keeping that way

Every `Tx.*` reference across all `.code` files now resolves in **both** `Text_EN.code` and
`Text_CN.code`, and neither locale has a key the other lacks.

This was not true before: the risk / risk-zone message families were referenced but never
defined (making `get_fanschat_risk_zone_message_list` return an all-null list — the cause of
the `# why the fuck are the suffixes null sometimes` comment), and a later rewrite of the
`VIP_*` block dropped eight keys that `VIP_Pool.get_vip_part_text` still reads
(`VIP_SubCondition_Risk_Panting`, `VIP_DetectionHigh`, `VIP_Futanari`, `VIP_Dashing`,
`VIP_TimedHandcuffObject`, `VIP_TimedHandcuffBack`, `VIP_WatchedNpc`, `VIP_ShowingOffNpc`).

Because a missing key evaluates to **null** rather than raising, this class of bug is silent
— it shows up as a blank chat line or a blank VIP request, not an error. Run this audit
after any edit to either locale file:

```sh
grep -rhno "Tx\.[A-Za-z0-9_]*" *.code    | sed 's/.*Tx\.//'  | sort -u > used.txt
grep -rhno "Loc\.[A-Za-z0-9_]*" Text_EN.code | sed 's/.*Loc\.//' | sort -u > en.txt
grep -rhno "Loc\.[A-Za-z0-9_]*" Text_CN.code | sed 's/.*Loc\.//' | sort -u > cn.txt
comm -23 used.txt en.txt   # used but undefined  -> blank text in game
comm -23 en.txt   cn.txt   # EN key with no CN twin
comm -13 en.txt   cn.txt   # CN key with no EN twin
```

All three should print nothing.

Note `VIP_ShowingOffWithNpc` now exists but its `elseif` in `get_vip_part_text` (line 243)
is still **unreachable**, because line 241 tests the identical string
`"ShowingOff,SubCondition_Vis_NPC"`.

### `{AREA}` placeholders are never substituted

`Hunter_Suffix_*` and `Hunter_ArrivedNear` contain a `{AREA}` token. Nothing in the project
replaces it — the only substitution helper, `replace_area_tag`, appears solely inside a
commented-out block in `Hunter_chat.code` and **does not exist**. `Hunter_chat.code`
sidesteps the problem by hardcoding English strings with `+areaName+` concatenation and
leaving the `Tx.*` versions commented out with the note `# Doesn't work`.

**Net effect: the 24 localised hunter prefix/suffix strings in this file are dead.** Hunter
chat is English-only regardless of the language setting.

Two options: (a) write `replace_area_tag(text, areaName)` using `Find` + `SubString` and
switch `Hunter_chat` back to `Tx.*`; or (b) restructure the hunter strings into
prefix/suffix pairs like `VIP_AreaPrefix`/`VIP_AreaSuffix` so plain concatenation works.

### Other

- **No `Locale_JA` yet — planned for a future version.** `meta.json` already exposes the `JA`
  boolean, but `FansChat.load` never tests `_settings.JA` and no Japanese locale thread
  exists, so turning the setting on currently does nothing. Adding it is mechanical: copy
  `Text_EN.code`, rename the label to `Locale_JA`, add an `elseif _settings.JA` branch to
  `load`. Keep the key audit above passing for three files instead of two.
- `Loc.VIP_DetectionHigh`'s comment says *"raises Manaka's Detection value above 1"*, while
  the same comment in `Text_CN.code` says *"above 100"*. The actual condition
  (`VIP_Pool` pool entry `"Detection>1"`) uses 1, matching the `conDetection_*` scale in
  `ConditionRewards.code`. The CN comment is wrong.
- The trailing "EN Localisation note to match GUI" comment block (lines 173–195) duplicates
  the `VIP_Action_*` values above it and the identical block at the bottom of
  `ConditionRewards.code`. Three copies of the same list will drift.
- Several `VIP_*` keys have no matching pool entry in `VIP_Pool.code` and can never be
  displayed: `VIP_Exposed_Any`, `VIP_InLight` (only `(InLight,IsDayTime)` is poolable),
  `VIP_VibrationLow`, `VIP_VibrationHigh`, `VIP_VibrationRandom`, `VIP_Bukkake`
  (commented out of the pool as non-functional), `VIP_Action_UseDildoWallFella1`.
  Not harmful, just dead weight.
