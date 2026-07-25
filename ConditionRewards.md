# ConditionRewards.code

The scoring engine, and the largest file in the mod (~1030 lines, roughly half of it
reference comments). Marked `wip v0.83`. The header says it is intended to be reusable
outside FansChat.

Three responsibilities:

1. **The score table** — every condition FansChat recognises and what it is worth.
2. **Visibility evaluation** — deciding how much of each true condition the camera can
   actually see.
3. **Sub-condition registry** — ~60 named `CreateCondition` objects that give the score
   table a vocabulary richer than the game's built-in condition keywords.

---

## 1. The score table

### Structure

```
table[<conditionString>] = {
    name    : String    # copy of the key
    guiName : String    # optional; shown to the player as "Your fans loved: X"
    rp      : Number    # reward (or penalty, if negative)
    index   : Number    # position in table.array
    co      : Condition # CreateCondition(conditionString, index)
}
table.array = [ <entries in insertion order> ]
```

### `MakeScoreTable()` → table
Constructs the table seeded with one entry, `[CoatDropped,Exposed_All]` at 50 RP
(guiName `"Coat Dropped"`).

### `AppendScoreTable(t, c, rp [, guiName])` → table
Adds or updates. Named or positional args. On an existing key **only `rp` is updated** —
`guiName` and the Condition object are left alone.

### `DefaultScoreTable()` → table
The shipped ~120-entry table. Called once from `FansChat.code`
(`scoreTable = DefaultScoreTable()`), and published as the `FC.scoreTable` global for other
mods.

Groupings, in file order:

| Block | Notes |
|---|---|
| Visibility reducers | Pervert Sign, Raincoat, Rubber Suit — score RP *and* tag themselves as concealing |
| Baseline exposure | `Exposed_None` (-10), `Exposed_Front` (19), `Exposed_Upper` (25), groin (20) |
| Handcuffs, peeing, lighting, sitting, dashing, futanari, toilet, bukkake, proximity, daylight | 5–100 |
| NPC visibility | `Watched` / `Peeing` / `ShowingOff` combinations, 30–70 |
| Orgasm | 10 rows: private → public → naked-public-peeing, 44–111 |
| ShowingOff × Detection tier | 14 rows, 33–199 — the biggest scores in the game |
| Common penalties | too private, too dark, bodypaint, `Invisible` (-222) |
| Face conditions | blindfold, lewd expression, ahegao, face reveal, 20–88 |
| `Action_*` | vending machines, dildos, laundry, undressing, doorbells, 25–100 |
| Pose actions | ~25 rows at 10–66 |
| Toys and cosplay | vibrators, pistons, plugs, piercings, bikinis, 10–50 |
| Cosplay set bonuses | 17 sets, 20–110 |

### Condition-string syntax reminder

`[a,b]` = AND, `(a,b)` = OR, `!a` = NOT, and they nest.
So `[Sitting, Exposed_All, SubCondition_Vis_Naked]` requires all three, while
`(InLight,IsDayTime)` requires either.

---

## 2. Visibility

### Tuning constants
| Name | Value | Effect |
|---|---|---|
| `visUpperBonus` | 0.33 | widens the arc in which `Exposed_Upper` counts |
| `visNudityBonus` | 0.2 | added when `SubCondition_Vis_Naked` is true |
| `visPoseBonus` | 0.3 | added to `crotch` when a pose/naked tag is present |
| `visMedBonus` | 0.4 | for cosplay that slightly protrudes from the silhouette |
| `visHighBonus` | 0.5 | for cosplay visible from nearly any angle |
| `visNegPenalty` | 0.1 | global penalty while wearing concealing cosplay |
| `visFlatPenalty` | 0.3 | subtracted per **failed** `Exposed_*` check |
| `visModHidden` | 0.5 | multiplier for `Hides_Breast` — **never applied, see bugs** |

`visFlatPenalty` is the AND/OR dial: raising it makes multi-exposure conditions behave like
AND (all checks must pass), lowering it makes them behave like OR.

### `ConditionVisibility(conString [, modHip, modChest])` → 0..n

The core routine. Returns a visibility multiplier for one condition string.

**Fast path:** if the string contains neither `"Expos"` nor `"Vis_"`, exposure is
irrelevant to this condition and it returns **1** (full credit, no geometry checked).

**Slow path:**
1. Apply the global concealing-cosplay penalty (`conCosplayNeg`).
2. If the string mentions `Vis_NPC`, call `NpcVis()` and keep `sumFocus`.
3. Accumulate `cBonus` from nudity / `Vis_Med` / `Vis_High` tags.
   `cAngleBonus = cBonus - 1`, which *widens* every angular threshold —
   `modifiedFacingThreshold = viewThresholds.front - cAngleBonus` and may go negative,
   letting a high-visibility item score from behind.
4. Compute "tagged" flags by substring-searching `conString` for `_Front`, `_Upper`,
   `_Hip`, `_HipCrouch`, `_Vis_Groin`, `_Vis_Breast`, `Exposed_Any`, `!Exposed_None`,
   `_Vis_Pose`, `_Vis_Naked`, `Futa`.
5. Run per-region checks against `viewCurrent` (front / upper / hipcrouch / hip / futa /
   face). Each passing check contributes `cVis = Max(cVis, thisRegionScore)`; each failing
   one adds `visFlatPenalty` to `cNotVis`.
6. `cVis -= cNotVis`, clamp at 0, then `cVis *= npcVis.focus`.

Note step 5 takes the **maximum** across regions, not a sum — one well-framed body part is
enough.

#### Orientation gates in step 5

All "which way is she turned" gates read **`viewCurrent.facing`** (raw, `+1` = facing the
camera, `-1` = facing away). They must never read `viewCurrent.front`, which
`Visibility.updateViewCurrent` floors at `0` — see the `facing` vs `front` section of
`Visibility.md`.

| region | gate | reads as |
|---|---|---|
| Front / Futa | `facing > modifiedFacingThreshold` | camera is in front of her |
| HipCrouch | `facing < modifiedFacingThreshold` | camera is *not* in front — mutually exclusive with the above |
| Hip (front-exposed) | `facing > modifiedFacingThreshold` | camera in front, breasts exposed |
| Hip (rear-exposed) | `facing < -modifiedFacingThreshold` | camera behind, groin/butt exposed |
| Futa side check | `facing > -0.33 && side < 0.66` | roughly front-on and not side-on |
| Face | `Min(0, facing)` halves the face rating when facing away | |

`modifiedFacingThreshold` goes negative as `cBonus` rises, which is what lets a
high-visibility item (`Vis_High`, nudity) score from side-on or behind. That mechanic was
inert while the gates read the clamped `front`.

`front` (= `viewCurrent.front * modChest`) is still used, but only as a 0..1 **magnitude**
in the score expressions — never as a direction test.

### `ConditionsToSnapshotData(ssd, sTable [, , state], requireExposure)` → snapshot data
Walks `sTable.array` **backwards**, checks each condition, and for every true one with
`vis > 0` records:

```
out.Conditions.name[]       # condition strings
out.Conditions.visibility[] # parallel array of 0..n multipliers
out.Conditions.dict[name]   # same, keyed  (built but never read)
```

Also back-fills `out.NPCs / .Camera / .CameraTarget / .Position` from `_state` if the
snapshot lacks them, and stashes `out.State = _state`.

**Early exits (produce zero conditions):** `requireExposure` set but `conExposedAny` false;
or `conFP.Check()` — first-person camera photos never score.

### `ScoreSnapshotData(sTable, cssd)` → result
Sums `Round(rp * visibility)` over every recorded condition, and tracks the single
highest-`rp` condition for the "Your fans loved: X" line and for hype.

```
out.rp           # total RP basis
out.highestName  # guiName of the best condition
out.highestScore # its raw rp (before visibility)
out.npcScore     # 1 per NPC in frame, +1 if SeesPlayer, +1 if SeesFlashing
```

Photos taken in `Apart` score 0.

### `NpcVis([npcList, camera])` → result
```
out.sumFocus     # sum of InFocus_NPC across all NPCs
out.highestFocus
out.highestNpc
out.NpcsInView   # list
```

### `OutputScoreTableNames(t)` → List
Returns every condition string in the table. Debug helper; not called anywhere.

---

## 3. Sub-condition registry

`CreateCondition(expr, id="Foo")` registers `SubCondition_Foo` as a keyword usable inside
any later condition string. This is how the score table refers to concepts the game engine
does not expose directly. The variable each is assigned to (`conNaked`, `conVisPose`, …) is
mostly irrelevant — **registration is the point** — except where the code calls `.Check()`
on the handle directly.

Registered ids, by group:

| Group | ids |
|---|---|
| Exposure logic | `None`, `Visible`, `Exposed_Any`, `NotAll`, `Coat_Open` |
| Visibility | `Vis_Naked`, `Vis_Pose`, `Vis_Groin`, `Vis_Breast`, `Vis_NPC`, `Vis_Med`, `Vis_High`, `Vis_Neg`, `Cos_Med`, `Cos_High`, `Cos_Neg`, `Hides_Breast`, `Hides_Groin`, `Vis_Face` |
| Face | `Exposed_Face`, `Face_Kink`, `Face_Lewd`, `Face_Orgasm` |
| Cosplay sets | `Set_Jumpsuit`, `Set_Guard`, `Set_Cowgirl`, `Set_WildBeast`, `Set_SuitA`, `Set_SuitB`, `Set_AdultSweater`, `Set_DownJacket`, `Set_SchoolUniformA`, `Set_SchoolUniformB`, `Set_Succubus`, `Set_TacticalMaid`, `Set_Ninja`, `Set_Sister`, `Set_Furry`, `Set_Bunny`, `Set_Pony` |
| VIP / misc | `Shibari`, `Kanban`, `Action_SwitchV`, `Action_SwitchP`, `Risk_Busting`, `Risk_Blushing`, `Risk_Panting`, `Risk_Overt`, `Walking_Pose` |
| Detection tiers | `Detection_Ninja` (≤0.15), `_VeryLow`, `_Low`, `_Normal`, `_Medium`, `_High`, `_VeryHigh`, `_Extreme` (≥2.33) |

Handles used directly by `.Check()`: `conFP`, `conNone`, `conVisible`, `conExposedAny`,
`conNaked`, `conVisPose`, `conGroin`, `conBreast`, `conCosplayNeg`.

The bottom third of the file (lines ~776–1028) is a hand-maintained reference of every
`Action_*` and `Cosplay_*` id in the game, written because *"the one in documentation is
frequently wrong"*.

---

## Notes / bugs / questions

### Fixed

- **Orientation gates read a value that could never be negative.** All five `viewCurrent.front`
  direction tests in `ConditionVisibility` now read `viewCurrent.facing`. See the
  *Orientation gates* subsection above and `Visibility.md`.
- **`front` was computed and then discarded.** Line 566 built `front = viewCurrent.front*modChest`
  and the score expression on the next line used the unmodified `viewCurrent.front`, so
  `modChest` had no effect even once the modifiers get wired up. Now uses `front`.
- **`Min(0, viewCurrent.front)` in the face rating was always `0`.** The "facing away halves
  the face rating" penalty never fired. Now `Min(0, viewCurrent.facing)`.
- **Detection tiers are now explicitly bracketed** — `"[Detection>=1.33,Detection<1.66]"` etc.
  Bare commas parse as AND, but these are the one place where an OR reading would have been
  catastrophic (all 14 ShowingOff × Detection rows firing at once), so they are no longer
  left to inference.
- **Gap at `Detection == 0.33`.** `Detection_VeryLow` was `<0.33` and `Detection_Low` was
  `>0.33`, so exactly 0.33 matched neither tier. `Detection_Low` is now `>=0.33`.
- **Per-frame log storm.** The `Vis_NPC` if/else at line 518 existed only to log and ran on
  every frame via the VIP focus meter. Removed. `npcScore`'s log is commented out.

### Confirmed bugs

- **Malformed condition string, line 175.** The `AdultToy_PistonFuta` entry ends
  `...,SubCondition_Vis_High"` — the closing `]` is missing. Whether CM2 rejects the
  condition or silently mis-parses it, this entry does not do what it reads as.

- **`Hides_Breast` / `Hides_Groin` / `visModHidden` are wired to nothing.**
  `ConditionsToSnapshotData` declares `chestMod = 1` and `hipMod = 1` (lines 464–465), never
  assigns them, and calls `ConditionVisibility(sTable.array[i].name)` **without** passing
  them. `ConditionVisibility` accepts `modHip`/`modChest`, defaults both to 1, and uses them
  at lines 566 and 604. So the entire "Pervert Sign hides your breasts" mechanic — which
  the file header documents at length and which the Pervert Sign / Raincoat table entries
  depend on — is inert. `conCheckHidesBreast` (line 703) is the only sub-condition with no
  `id=`, so it can only be used by handle, and it never is.

- **Table order is reversed relative to the comment.** Line 40 says the reducers *"should be
  first in the table so they get checked first and can apply penalties"*, but
  `ConditionsToSnapshotData` iterates `i = Count()-1` **downward**, so the reducers are
  evaluated **last**. Moot while the modifiers are dead (above), but it must be fixed before
  wiring them up. Either iterate forwards or move the reducers to the end.

- **`NpcVis` ignores its arguments.** Lines 388–391 read
  `if _args[0] == null: npcList = Copy(_state.NPCs,...)` — the non-null branch never assigns
  `npcList` from `_args[0]`. Same for `camera`. Passing arguments produces an undefined
  `npcList` and a crash or a null loop. It works today only because the single call site,
  line 516, is `NpcVis()` with no arguments.

- **`Find` arguments are reversed at line 320.** The signature is
  `Find(SubString, String)`. `ScoreSnapshotData` does
  `Find(cssd.Position.stage, "Apart")` — searching for the stage name *inside* the literal
  `"Apart"`. `FansChat.code` line 211 has it the right way round
  (`Find("Apart", _state.Position.stage)`). It happens to produce the correct answer for
  every real stage name, but only by luck.

- **`requireExposure = False` / `exposed = False`, lines 430–431.** Capital `F`. CM2's
  literal is lowercase `false` (see `syntax/cm2.xml` keyword list); `False` is an undefined
  identifier and evaluates to null. Then line 454 tests `if requireExposure && !exposed`.
  Null happens to be falsy here so the behaviour is accidentally correct, but this is
  exactly the capitalisation sensitivity `AGENTS.md` warns about. `FansChat.code` line 20
  has the same `False`.

- **`state` parameter is read from the wrong slot and then unused.** Lines 424–428 pull it
  from `_args[3]` while `ssd` is `_args[0]` and `sTable` is `_args[1]` — index 2 is skipped.
  The resulting `state` variable is never referenced; line 442 uses `_state` directly.

### Suspicious

- **`taggedX = Max(0, Find(...))` conflates "found at index 0" with "not found".** Every
  tag test uses this idiom. It is safe today because every multi-part condition string
  starts with `[`, so a tag can never sit at index 0 — but a single-token entry like
  `"Exposed_Front"` would break it (`Find("_Front", "Exposed_Front") = 7`, fine; but a
  hypothetical `"_Front..."` would not be). Use `>= 0` explicitly.

- **Negation is invisible to the tag scan.** `Find("_Front", "[X,!Exposed_Front]")` returns
  a hit, so a condition that requires the front *not* be exposed still runs the front
  visibility check and can collect `visFlatPenalty`. The README already flags this
  (*"this system does not handle negative conditions"*); worth deciding whether to scan for
  `!` before each tag or to forbid negated `Exposed_*` in the table.

- **`cVis *= npcVis.focus` is unbounded.** `focus` is `NpcVis().sumFocus`, i.e. the sum over
  all NPCs of `InFocus_NPC`, which itself returns `Max(1, dist/npcVisDistance)` — always
  ≥ 1 and *increasing* with distance (see `Visibility.md`). Every `Vis_NPC` condition is
  therefore multiplied by at least 1.0 per visible NPC, with no cap. Given the ShowingOff ×
  Detection rows top out at 199 RP, a crowd scene can inflate the score enormously.

- **Live state during scoring.** `ConditionVisibility` reads the module-level `viewCurrent`
  and calls `ManakaDotCamera()`, `_state.Crouching`, `_state.Coat.Dropped` — all *current*
  values, not the values at shutter time. Scoring runs one or more frames after the
  snapshot. `out.State = _state` has an honest comment acknowledging this
  (*"because gallery does not keep entire state"*).

- **Redundant and unreachable code in `ScoreSnapshotData`.** Line 335
  `highestScore = Max(highestScore, basis)` sits inside `if basis > highestScore`. The
  `exit:` label at line 348 is never the target of a `Goto` and its `_result = rp` is
  overwritten at line 385. Lines 340 and 342 log unconditionally on every scored condition,
  as does line 345 and the NPC loop at 365 and 380 — this is a per-photo log storm.

- **`highestName`/`highestScore` ignore visibility.** The "best condition" is chosen by raw
  `rp`, so a barely-visible 199-point condition beats a perfectly-framed 100-point one, and
  hype (which uses `bestScore`) follows the same ranking. Deliberate?

- **Registered but never referenced anywhere:** `Cos_Med`, `Kanban`, `Risk_Busting`,
  `Risk_Blushing`, `Risk_Overt`, and `Cos_High` (comment-only). `Risk_Panting` and
  `Walking_Pose` are used by `VIP_Pool.code`. `conCoatOpen`/`Coat_Open` and
  `conNotAll`/`NotAll` — `NotAll` *is* used in the Orgasm rows; `Coat_Open` is not.

### Unbracketed comma lists — resolved

The CM2 docs define `[a,b]` as AND and `(a,b)` as OR but say nothing about a comma list with
**no** brackets. **A bare comma defaults to AND.** So the several dozen unbracketed strings
across this file and `VIP_Pool.code` (e.g. `"AdultToy_Vibrator,SubCondition_Vis_Groin"`,
`"!Skill_Slow,!Skill_TimeStop"`) do what they read as.

The `conDetection_*` range pairs have been explicitly bracketed anyway, because they were the
one case where an OR reading would have made all 14 ShowingOff × Detection rows (33–199 RP)
fire on a single photo. The remaining bare-comma strings are left as-is: they are correct
under AND, and `VIP_Pool.get_vip_part_text` matches its pool strings by **exact string
equality**, so bracketing a pool entry means editing the pool and the lookup table in
lockstep — churn with no behavioural change.

Still worth a look: `conCosplaySet_Sister` (line 748) opens with `(...)`, continues with
unbracketed commas, and has a **stray closing `]`** with no opener. That one is malformed
regardless of how bare commas parse.

### Questions

- Was the intent that this file be usable standalone? It currently depends on
  `viewCurrent`, `viewThresholds`, `lerp`, `Normalize`, `InFocus_NPC` and `Copy` from three
  other files, none of which it declares.
- The Detection tier boundaries (`0.15 / 0.33 / 0.75 / 1.33 / 1.66 / 2.00 / 2.33`) look
  hand-tuned. Is there a reference for the game's actual Detection range?
