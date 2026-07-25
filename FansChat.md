# FansChat.code

The entry point and orchestrator. Owns the Messenger app, the photo state machine, RP/fan
economy, risk-zone areas, the anonymity gauge, and the events published for other mods.

Everything of consequence lives in one long thread, `mainThread`, structured as a chain of
`Goto` checkpoints.

---

## Global scope (runs at load)

Working variables, view thresholds, mission panels, and assets:

```
viewThresholdSide/Front  = 0.33
viewThresholdFace        = 0.8
viewThresholdBody        = 0.5
viewThresholdCrotch      = 0.8
viewThresholds  = {front, face, body, crotch, side}   # read by ConditionRewards
viewCurrent     = {front, face, body, crotch, side}   # written by Visibility.updateViewCurrent

fans_hypeTarget = 200 + _state.Rank
fans_tier1..4   = 100 / 1000 / 10000 / 100000

mp_cam   # photo cooldown gauge
mp_hype  # fan hype gauge
mp_anon  # anonymity gauge

scoreTable = DefaultScoreTable()      # ConditionRewards.code
anonTable  = DefaultAnonymityTable()  # Anonymity.code

sndChatNotify = snd/quiet_ui_menu_button_confirm_13.ogg
sndCamera     = snd/theplax__camera-beep-and-click.wav
```

## Published globals (the mod's public API)

Documented in `README.md` under *Developers*. Written by `updateGlobals`,
`photoCooling`, `mainLoop` and `Visibility.updateViewCurrent`:

| Global | Meaning |
|---|---|
| `FC.fans` | current fandom (read/write — writing it feeds back into `_save.fans`) |
| `FC.fans_hype` | current hype; fans increase at `200 + Rank` |
| `FC.photoCool` | camera heat, counts up to `_settings.photoCooldown`; 0 means a photo was just taken |
| `FC.anonymity` | latest anonymity rating |
| `FC.viewCurrent` | latest per-region view ratings |
| `FC.scoreTable` | the whole condition table |
| `FC.Tx` | the active locale list |
| `FC.zone_Risk` | **broken, see bugs** |

## Published events

| Event | Payload | When |
|---|---|---|
| `FC.photoSent` | `view, imageref, anon, photoInRiskZone, faceRevealed` | shutter, before scoring |
| `FC.photoScored` | `photoResultData, snapConditions, image, anon, hype, photoScore` | after scoring |
| `FC.vipDenied` | — | player denied a VIP request |
| `hunter_warning` | `position, area, level, anon` | risky photo (consumed by `Hunter_chat.code`) |
| `hunted_add_hunter` | `source, avatar_type, position` | spawn a hunter (consumed by the *Hunted* mod) |
| `hunted_alert_hunters` | `count, position` | wake existing hunters |
| `fanschat_spawn_hunter` | `position, area, level, anon` | **no listener registered — see bugs** |

## Consumed events

`FC.takeNewPhoto` — any mod can fire this to trigger a photo (`waitforbutton`, line 210).

---

## Text helpers

Six functions returning message lists, all of the form
`CreateList(Tx.Key_0, Tx.Key_1, ...)`:

`get_fanschat_risky_message_list`, `get_fanschat_risk_zone_message_list`,
`get_fanschat_normal_prefix_list`, `get_fanschat_normal_suffix_list`,
`get_fanschat_vip_prefix_list`, `get_fanschat_vip_suffix_list`.

> The first two reference keys that **do not exist** in either locale file. See bugs.

---

## `load` thread

Initialises `_save.fans` (default 10) and `FC.fans`, picks a locale thread from
`_settings.CN` / `_settings.EN`, pulls `Tx` out via `locale.Output()`, publishes `FC.Tx`,
then starts `mainThread`.

---

## `mainThread` — the photo state machine

```
step1 ──▶ waitForCooldown ──▶ waitforbutton
                                 ├─ at home?  ──▶ homeWarning ──▶ chatoutput ──▶ step1
                                 ├─ button 0 / hotkey / FC.takeNewPhoto ──▶ photoTake
                                 └─ button 1  ──▶ denyRequest ──▶ step1

photoTake ──┬─ anon < anonRefusal ──▶ refusePhoto ──▶ chatoutput ──▶ step1
            └─ photoSend
                 ├─ useHunted ──▶ photo_Hunted ──▶ scorePhoto
                 └─ else       ─────────────────▶ scorePhoto
                                                    └─▶ chatoutput ──▶ awardRp ──▶ step1
```

### `step1`
Resets per-cycle state, refreshes the VIP request, posts the fan count and the current VIP
request to chat and HUD, and arms the `waitForCooldown` listener.

### `waitForCooldown` / `waitforbutton`
Shows the two chat buttons once `photoCool >= _settings.photoCooldown`, then waits for a
click, the `key1` hotkey, or the `FC.takeNewPhoto` event. Photos are refused in any stage
whose name contains `"Apart"`.

### `denyRequest`
Generates a replacement VIP request, applies a 100 RP penalty, and removes 10% of fans
(`_save.fans = Ceil(_save.fans * 0.9)`).

### `photoTake`
Refreshes `viewCurrent`, resets the cooldown, computes anonymity — but **only if her face is
actually in frame**:

```
if viewCurrent.face > 0.25 && viewCurrent.front > 0
    anon = CheckAnonymity(anonTable)
else
    anon = 1                # face not visible ⇒ perfectly anonymous
```

Then creates a 512×512 / 60° FOV `Snapshot`, and sets two risk flags:
`faceRevealed` (anon below `_settings.anonThreshold`) and `photoInRiskZone` (inside or
within 0.2 m of any previously-marked area).

### `photoSend`
Saves the snapshot (deleting the file again unless `_settings.file_keep`), flashes the
screen, plays the shutter, appends a new risk area at the current position, and builds the
fan-reply chat lines.

Hunter risk is derived from face exposure:

```
faceRisk  = 1 - anon
headRisk  = (viewCurrent.face - 0.5) * 2      # both clamped to 0..1
totalRisk = faceRisk*0.7 + headRisk*0.3

totalRisk <= 0.5 : hunterChance = 0.2 * (totalRisk/0.5)
totalRisk >= 1.2 : hunterChance = 0.8
else             : t = ((totalRisk-0.5)/0.7)^2 ; hunterChance = 0.2 + t*0.6

hunterLevel = 1 / 2 / 3  at hunterChance < 0.15 / < 0.3 / else
maxReplies  = RandomInt(0,2) / (1,3) / (2,4) by level
```

### `photo_Hunted`
Only entered when `_settings.useHunted`. Two paths:

- **`lowAnon`** — posts the risky/risk-zone chat lines, then with probability
  `lowAnonTriggerChance` fires `hunter_warning` and `hunted_add_hunter`, and stashes the
  target position in the `fanschat_target_*` globals for `Hunter_chat.code` to route.
- **`else if Random() < hunterChance`** — coin-flip between `hunted_alert_hunters`
  (wake existing hunters) and `fanschat_spawn_hunter`.

### `scorePhoto`
```
apply_vip_current_result()                     # VIP payout, if the request was met
photo  = ConditionsToSnapshotData(photo, scoreTable, requireExposure=false)
result = ScoreSnapshotData(scoreTable, photo)

basis   = Max(0, result.rp) * _settings.conditionScoreScale
arisk   = (photo.Detection + photo.RpBonus)/2      # if useAbstractRisk, else 1
score   = (basis + fanScore)/2 * arisk             # only when basis > 0
payout  = Ceil(score)

fans_hype += (result.highestScore * arisk) - (_settings.fans_boredom * Rank/2)
if fans_hype > fans_hypeTarget:
    newFans = Ceil(100 * _settings.fans_bumpScale * (1 + Rank/7))
```

Then it strips brackets/commas out of `highestName` for the "Your fans loved: X" line,
merges the score messages with the fan replies, and hands the list to `chatoutput`.

### `chatoutput`
Recursive delayed-message printer. Each entry is
`{text, align, user, delay, hud}` where `hud` is `"chat"`, `"hunter"` or anything else
(routed to `Info_Add`). Jumps to `nextstep` when the list is exhausted.

### `awardRp`
`AddCurrentEarnRP(nextPayout)`, sound, back to `step1`.

---

## Per-frame listeners

| Listener | Job |
|---|---|
| `mainLoop` | pulses risk-area colour; every `mainLoopPeriod` (0.1 s) calls `updateViewCurrent` and `CheckAnonymity`; resets areas and hype on stage change |
| `photoCooling` | advances `photoCool`, drives `mp_cam`, publishes `FC.photoCool` |
| `anonGauge` | shows `mp_anon` for 3 s whenever the chat opens or the stage changes with her face in view |
| `debugloop` | on the `p` key, logs every NPC currently in frame |

## Risk-area helpers

`showAreaSafe` (blue, fading over ~3 s), `showAreaRisk` (magenta, pulsing),
`areasAppend` (adds a 3 m-radius cylinder at the current position; skipped in `Convenience`
and `FashionShop`), `areasReset` (called on stage change).

---

## Notes / bugs / questions

### Confirmed bugs

- **The Deny Request penalty does nothing.** Line 226:
  ```
  penalty = GetCurrentEarnRP()-100
  SetCurrentEarnRP = Max(0, penalty)      <-- assignment, not a call
  ```
  This creates a local variable named `SetCurrentEarnRP` and never calls the function. The
  chat still says "-100 RP" and the 10% fan loss *does* apply, so the player sees a penalty
  message with no RP effect. Fix: `SetCurrentEarnRP(Max(0, penalty))`.

- **The fan bonus is always 0.** Lines 541–552:
  ```
  fanScore = 0
  fanScoreBase = (basis - _settings.fans_boredom*_state.Rank)   # computed, never used
  if _save.fans > fans_tier1
      fanScore += (_save.fans-fans_tier1)*fanScore/fans_tier1   # fanScore is still 0
  ...
  ```
  Every tier multiplies by `fanScore`, which starts at 0 and therefore stays 0 through all
  four tiers. `fanScoreBase` — clearly the intended seed — is never referenced.
  **Net effect: fan count contributes nothing to photo RP**, contradicting the README
  ("RP reward for photos is increased based on the number of Fans") and making
  `_settings.score_fansScale` and `fans_boredom` inert on this path. This is the single
  biggest gameplay bug in the file. Presumably `fanScore = fanScoreBase` was meant to
  precede the tier block.

- **`FC.zone_Risk` publishes null.** Line 804 reads `Global("FC.zone_Risk", zone_Risk)` —
  the variable is `zone_risk` (lowercase `r`). `zone_Risk` is undefined, so the global is
  set to null. Capitalisation-sensitive language, per `AGENTS.md`.

- **`areasReset` breaks the risk zone.** Line 749: `zone_risk = CreateZone(zone_risk)` —
  passes the old Zone object where the `area_list` is expected. Every other construction
  site uses `CreateZone(area_list)`. Since `areasReset` runs on **every stage change**, the
  risk zone is likely broken from the first time the player walks through a portal.

- **Low-anonymity flag gets cleared by the risk-zone check.** Lines 263–277:
  ```
  if anon < _settings.anonThreshold
      area_lastHunting = true ; lowAnon = true ; faceRevealed = true
  if zone_risk.Inside() || zone_risk.DistanceToNearest()<0.2
      area_lastHunting = true ; lowAnon = true ; photoInRiskZone = true
  else
      area_lastHunting = false          <-- unconditional reset
  ```
  A face-revealing photo taken *outside* any risk zone has `area_lastHunting` reset to
  false by the `else`, so the areas never pulse magenta even though `lowAnon` is true. The
  two checks need to be combined (`if A || B` / `elseif` chain) rather than sequential.

- **Missing localisation keys produce blank chat.** `get_fanschat_risky_message_list` and
  `get_fanschat_risk_zone_message_list` reference
  `Tx.FansChat_LowAnonDanger_1..4` and `Tx.FansChat_PhotoInRiskZone`, `_1`, `_2` — none of
  which exist in `Text_EN.code` or `Text_CN.code`. Risk-zone messages are **always** null;
  risky messages are null 5 times out of 6. This is the cause of the
  `# why the fuck are the suffixes null sometimes` comment at line 377. See `Text_EN.md`.

- **`fanschat_spawn_hunter` has no listener.** Line 502 fires it (roughly half the
  non-lowAnon hunter rolls), but `Hunter_chat.hunter_chat_main` never registers
  `fanschat_spawn_listener`. Those spawns are silently dropped. See `Hunter_chat.md`.

- **`fc_hud` is started twice.** Line 41 (global scope) and line 109 (inside `mainThread`).
  Only the second is used; the first leaks six Text objects. See `Hud.md`.

- **Reply lists skip their last entry.** Lines 372–373 use
  `RandomInt(0, prefix.Count() - 1)`. `RandomInt`'s upper bound is already **exclusive**, so
  the `-1` makes the final element unreachable. Elsewhere in the same file (lines 404, 410)
  the same idiom is written correctly as `RandomInt(0, message.Count())`. Note the
  `get_fanschat_*_list` functions also end their `CreateList` with a trailing comma
  (`..._5,)`) — confirm whether CM2 creates a null slot for that; if it does, the `-1` is
  masking it and "fixing" one without the other will start producing blank replies.

- **`chatOpenAlready = False`** (line 20) uses capital `F`. CM2's literal is lowercase
  `false`. The variable is unused, so no impact, but the same slip appears in
  `ConditionRewards.code`.

- **`buttonIdMain` looks wrong.** Line 203:
  `buttonIdMain = CreateList(btnLabelTake=0, btnLabelDeny=1)` creates a list keyed by the
  literal strings `"btnLabelTake"`/`"btnLabelDeny"`, not by the button labels held in those
  variables. Since `chat.Clicked()` is compared against plain `0`/`1` in `waitforbutton`,
  the list appears to be doing nothing — worth confirming what `SetButtons`' third argument
  expects.

### Suspicious / design questions

- **`anon < _settings.anonThreshold` is a float comparison** — the code comments on this
  itself at line 263. A player who sets the threshold to exactly their current anonymity
  gets unreliable results. Worth an epsilon, or snapping the slider to coarser steps.
- **`image=file` in the `FC.photoScored` event** (line 630). `file` was assigned in
  `photoSend`; `scorePhoto` receives `imageRef` as a Goto parameter and uses that
  everywhere else. If `Goto` parameters shadow rather than extend the thread scope, `file`
  may be stale or null here. Should be `image=imageRef`.
- **`highestName` bracket-stripping (lines 583–612) is fragile.** It hunts for the first
  `(`/`[` within the first 3 characters and the first `)`/`]`/`,` anywhere, then
  substrings. It runs on `guiName` (a plain human string like `"Coat Dropped"`) when one
  exists, and on the raw condition string otherwise — so it only matters for the ~10 table
  entries with no `guiName`, where it produces something like `Exposed_None`. Simpler fix:
  give every table entry a `guiName` and delete the parsing.
- **`secondsTimer` never reaches 1.** `mainLoop` resets it to 0 the moment it hits 1, and
  `area_lastAlpha = Sin(secondsTimer*6)*0.1` is then always in `[0, 0.1]` — so the "risk
  pulse" tops out at 10% alpha and the comment "3 pulses per second" does not match
  (`Sin` of a value that only ever spans 0..6 radians gives slightly under one full cycle).
- **`_settings.anonThreshold` is a 0–2 slider**, but `Anonymity.CheckAnonymity` can never
  exceed ~0.83 in practice (see `Anonymity.md`). Anything above 0.83 makes every photo
  risky. The slider range should probably be 0–1, or 0–0.85.
- **`updateGlobals` treats the globals as authoritative.** For each value it *reads back*
  from the global if one exists (`_save.fans = Global("FC.fans")`), which is what makes them
  writable by other mods — but it means a mod that sets `FC.fans` to garbage corrupts the
  save. Deliberate?
- **`photo_Hunted` has heavily nested dead branches** — lines 434–458 include
  `if spawnPos != null / if spawnPos != null` (the same test twice), several `if`/`else`
  pairs whose bodies are entirely comments, and a 15-line commented-out duplicate of the
  spawn logic at 483–496. This section badly wants a cleanup pass.
- `galleryRPSum`, `nextPayout`'s early init, `mainthread = 0`, and the commented `hud_chat`
  block (lines 111–119) are all leftovers.
- **`ConditionsToSnapshotData(..., requireExposure=false)`** — the exposure pre-screen is
  always off. Is `requireExposure=true` ever intended to be used, or should the parameter go?

### Questions

- What is `area_lastSize = 3` in? Metres of radius — is 3 m tuned, or a placeholder? The
  README says the only way to clear all circles is to go home; is a decay-over-time or
  per-photo cap on the list worth adding? (`area_list` grows unboundedly within a stage,
  and `showAreaSafe` iterates all of them every frame.)
- `photoCooldown` defaults to 10 s and `mainLoopPeriod` to 0.1 s. Is the 10×/sec polling
  rate for `updateViewCurrent` + `CheckAnonymity` a deliberate performance budget?
- The `FC.*` globals are described in `README.md` as a stopgap — *"Sorry i haven't figured
  out Events yet"* — but `SetEvent`/`GetEvent` are now used for `FC.photoSent` /
  `FC.photoScored`. Is the plan to migrate the getters to events too, or keep both?
