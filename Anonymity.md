# Anonymity.code

Owns the "is Manaka recognisable?" mechanic. Builds a lookup table of face-concealing
cosplay items, then scores how well her face is covered right now.

The anonymity value drives:
- whether Manaka refuses to take the photo at all (`_settings.anonRefusal`)
- whether the photo is flagged "low anonymity" and raises hunter risk (`_settings.anonThreshold`)
- the gauge shown in `mp_anon` while the FansChat app is open
- the `FC.anonymity` global published for other mods

---

## Data model

An **anonymity table** is a List used as a dictionary plus an index array:

```
table[<cosplayId>] = {
    name  : String   # copy of the key, for logging/UI
    face  : { mouth, eyes, hair }   # each 0..1, how much that region is concealed
    index : Number   # position in table.array
    co    : Condition # CreateCondition("Cosplay_"+id, index)
}
table.array = [ <the same entries, in insertion order> ]
```

`table.array` exists so `CheckAnonymity` can iterate without needing key enumeration.

---

## Functions

### `MakeAnonymityTable()` → table
Constructs an empty table seeded with the one non-cosplay entry, `"EyeMask"`
(`AdultToy_EyeMask`, `eyes = 1`). Everything else is cosplay and gets added by
`AppendAnonymityTable`.

### `AppendAnonymityTable(t, c, face)` → table
Adds or updates one entry. Accepts named (`t=`,`c=`,`face=`) or positional args.
If the key already exists only `face` is overwritten (the Condition object is reused).

`c` is the bare cosplay id — the `Cosplay_` prefix is added internally.

### `DefaultAnonymityTable()` → table
The shipped table. Called once from `FansChat.code` (`anonTable = DefaultAnonymityTable()`).

| Cosplay id | mouth | eyes | hair | (item) |
|---|---|---|---|---|
| `AdultToy_EyeMask` (implicit) | 0 | 1.0 | 0 | Eye Mask |
| `m_cosplay_general_head_mask` | 1.0 | 0 | 0 | Mask |
| `m_cosplay_general_head_glasses` | 0 | 0.5 | 0 | Glasses |
| `m_cosplay_general_head_sun_glasses` | 0 | 0.9 | 0 | Sunglasses |
| `m_cosplay_general_head_osyaburi` | 0.33 | 0 | 0 | Pacifier |
| `m_cosplay_general_head_kuchikase` | 0.33 | 0 | 0 | Gag |
| `m_cosplay_general_head_eye_censor` | 0 | 1.0 | 0 | Black Censor Bar |
| `m_cosplay_general_head_mekakushi` | 0 | 1.0 | 0 | Blindfold |
| `m_cosplay_general_head_houtai` | 0 | 1.0 | 0.1 | Bandage Blindfold |
| `m_cosplay_ninja_omen` | 0.1 | 1.0 | 0.1 | Face Mask |
| `m_cosplay_ninja_mask` | 0.7 | 0 | 0 | Ninja Mask |
| `m_cosplay_sister_head` | 0 | 0 | 0.5 | Veil |
| `m_cosplay_sister_face` | 0.8 | 0 | 0 | Face Veil |
| `m_cosplay_latex_pony_full_face` | 1.0 | 1.0 | 0.5 | Full-Face Mask |
| `m_cosplay_latex_pony_head` | 0.6 | 0 | 0 | Pony Headgear |

### `CheckAnonymity(table)` → Number 0..1
Iterates `table.array`, and for every entry whose `.co.Check()` is true takes the
**per-region maximum**:

```
checkMouth = Max over worn items of face.mouth
checkEyes  = Max over worn items of face.eyes
checkHair  = Max over worn items of face.hair
anonymity  = Min(1, (checkMouth + checkEyes + checkHair) / 3)
```

Returns 0 when nothing is worn. Called from `FansChat.photoTake`, `FansChat.anonGauge`,
`FansChat.mainLoop` and `FansChat.updateGlobals`.

---

## Notes / bugs / questions

- **The header comment does not describe the code.** Lines 69–72 say *"Two of the three
  face regions (mouth, eyes, hair) must have greater than 0 Anonymity."* No such rule
  exists in `CheckAnonymity` — it is a straight mean of the three maxima. The
  min/max-average formula that would express something like it is commented out at lines
  92–94. Either implement the rule or fix the comment; right now the comment is what a
  reader will trust.
- **Ceiling is unreachable with one item.** Because the score is `(m+e+h)/3`, the best
  single item is the Full-Face Mask at `(1+1+0.5)/3 = 0.83`. Nothing covers hair fully, so
  1.0 anonymity is only reachable by stacking Veil (hair 0.5) with a full-face mask — and
  even that caps at 0.83. Given `_settings.anonThreshold` is a 0–2 slider, any threshold
  above 0.83 makes every photo "risky". **Question: is 0.83 the intended practical
  maximum, or should hair coverage go higher?**
- **Glasses alone scores 0.17**, below the 0.3 default threshold — so the README's "wear
  masks, glasses or veils" is only true for masks and full-face gear. Sunglasses alone
  gives 0.3 which is *exactly* the default threshold, i.e. on the wrong side of the
  strict `<` comparison. See also the float-comparison note in `FansChat.md`.
- **`MakeAnonymityTable` has an unreachable `exit:` label** (lines 42–43) followed by a
  duplicate `_result = table`. Nothing ever `Goto`s it. Harmless but confusing.
- **`table[...].index` is written but never read.** The comment says it would save a scan
  when adjusting values at runtime; nothing does that yet.
- The condition id passed to `CreateCondition(..., table.array.Count())` is a *numeric*
  id, unlike the string ids used all over `ConditionRewards.code`. Inconsistent, but these
  conditions are only ever checked through the `.co` reference so the id is unused.
- The trailing comment block (lines 101–115) duplicates the table above it and will drift.
