# Text_CN.code

Simplified Chinese localisation. Structurally identical to `Text_EN.code`: one thread
`Locale_CN`, ~120 `Loc.<Key>` assignments, and an `Output:` sub-label returning the list.

**Read `Text_EN.md` first** — the usage contract, key groups, and the missing-key /
`{AREA}` bugs are shared and are documented there rather than repeated here. This file
covers only what is specific to the CN translation.

Credit: CN translation by *useruser9527* (FansChat v16).

---

## Key parity with `Text_EN.code`

Verified: the two files define **exactly the same key set** — no key exists in one and not
the other, and every `Tx.*` reference in the codebase resolves in both. `Text_EN.md` has the
`grep`/`comm` audit; re-run it after touching either file.

---

## Untranslated entries

Values still in English carry a leading `**` marker, the convention used throughout the
project (`meta.json` uses the same marker). The current backlog:

| Key | Note |
|---|---|
| `FansChat_LowAnonDanger_1..5` | new risk-reaction lines |
| `FansChat_PhotoInRiskZone_1..3` | new risk-zone lines |
| `VIP_SubCondition_Risk_Panting`, `VIP_DetectionHigh`, `VIP_Futanari`, `VIP_Dashing`, `VIP_TimedHandcuffObject`, `VIP_TimedHandcuffBack` | Rank-7+ / Futanari / hard-mode conditions |
| `VIP_Watched`, `VIP_ShowingOff`, `VIP_ShowingOffWithNpc` | NPC-audience conditions |
| `Hunter_Lost_1`, `Hunter_Lost_2` | new hunter lines |

All of these post-date the v16 CN translation pass. `VIP_WatchedNpc` and `VIP_ShowingOffNpc`
*were* translated but had a stale `**` left on them; the marker has been stripped.

---

## Notes / bugs / questions

- **The `**` markers render in-game.** They are plain characters in the string, not a
  processed sigil — nothing in the codebase strips them. A CN player sees `**Dashing` in the
  VIP panel. That is arguably the desired signal for an untranslated string, but it means a
  marker left on an already-translated value (as happened with `VIP_WatchedNpc`) leaks into
  the UI. Either strip them at load, or move the marker into a trailing comment.
- **Comment discrepancy vs EN.** Line 165's comment says Detection above **100**; the EN
  file says above **1**. The pool entry is `"Detection>1"` and `ConditionRewards.code`
  scales Detection thresholds from 0.15 to 2.33, so **1** is correct and the CN comment is
  wrong. (The in-game "Manaka" menu may well display it as a percentage, which would
  explain where 100 came from — worth confirming which number the player actually sees.)
- The `{AREA}` placeholders in `Hunter_Suffix_*` are present and correctly placed for
  Chinese word order (`你在{AREA}，对吧？`) — which makes the missing substitution helper
  more of a loss here than in English, where `Hunter_chat.code`'s hardcoded
  `" You're at the "+areaName+"..."` concatenation at least produces valid text. Chinese
  players get the hardcoded English strings.
- **Locale selection is a set of independent booleans, not an enum.** `meta.json` defines
  `EN`, `CN`, `JA` as three separate `Boolean` settings, and `FansChat.load` tests
  `if _settings.CN elseif _settings.EN`. Enabling both silently prefers CN; enabling
  neither falls through to EN. An `Enum` setting type is supported by CM2 and would make
  this a single mutually-exclusive control. **Question: was the boolean split deliberate
  (e.g. for a future mixed-language mode) or just historical?**
- No `Text_JA.code` exists despite the `JA` setting and the three-language goal in
  `AGENTS.md`. **JA is planned for a future version, not this one.** Adding one is
  mechanical: copy this file, rename the label to `Locale_JA`, and add an `elseif
  _settings.JA` branch to `FansChat.load`.
