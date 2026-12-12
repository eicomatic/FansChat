# Update/maintain Condition Compatibility system
## Description
- CM2 uses long strings with special syntax to create complex boolean test for ingame status.
- Many of the sub-strings are mutually exclusive in-game. `matrix.code` is our custom-built
  compatibility-check engine + a sparse blacklist of the known impossible combos.
- condition reference is in the `reference/` directory (`conditions-doc.md`, `conditions-logged.md`).
- condition API documentation is in the `syntax/` directory.
- The wishlist of conditions still to add rules for is `conditions-for-matrix.md`.

## Status (2026-08)
Engine + dual input are **done**. Remaining work is **integration** and **rule coverage**.

### DONE
- `matrix.code` handles BOTH datatypes: a Condition String (eg `[Sitting,Action_KaikyakuFella]`,
  an OR-group `(A,B)`, a negation `!(Blindfolded,...)`) AND a List of fragment Strings (eg
  VIP_Pool.code's `parts`). This is unified through `get_fragments` / `split_top_level` — so
  `GetCompatibilityConflicts` already takes either datatype; **no separate string method needed**.
- Rule kinds: `pair`, `members`, `solo` (the old `prefix` kind was refactored to `solo`), `hub`.
- `hub` (added 2026-12-07) is the one-to-many kind: `CreateList(kind="hub", hub="X",
  others=CreateList("A","B","C"), reason="...")`. Conflict when `hub` is present together with
  **any single** entry of `others`. The `others` entries are never checked against each other,
  which is what separates `hub` from `members` (mutually exclusive set) — `Crouching,Moving` is
  a valid combo, `HandcuffsObject,Crouching` is not.
  - Matching is flat per-fragment presence, identical to `pair`, so `hub` inherits the same
    OR-group caveat noted at the bottom of `GetCompatibilityMatrix`.
  - Known ceiling (marked `ponytail:` in `matrix.code`): an `others` entry that is a substring
    of the `hub` tag self-matches and makes the rule always fire. Authoring error, unguarded.
  - The five identical `HandcuffsObject` `pair` rules were collapsed into one `hub` rule, and
    their shared reason string reworded to `"can't move or act while cuffed to map object"`.
    Any code matching on that exact reason text needs updating.
- Negation (`!`) and OR-groups (`(...)`) handled correctly (see header comments).
- Self-test in `FansChat.code` (behind `debugInput`) exercises strings, OR-groups, nested
  groups, negation, List input, the `hub` kind, and per-tier dedupe (6 live cases, enabled,
  not commented out).
- `CleanCondition` also collapses **exact-duplicate fragments, per bracket tier** (added
  2026-12-07), via the new recursive `dedupe_tier(s)` helper:
  - `[Exposed_Front,Dashing,Dashing]` → `[Exposed_Front,Dashing]`
  - `([Exposed_Front,Dashing,Dashing],Dashing)` → `([Exposed_Front,Dashing],Dashing)` — the
    outer `Dashing` is a sibling of the `[...]` group, not of its contents, so it survives.
  - Only siblings of the same tier are compared. Matching is exact string equality *after*
    each fragment is itself deduped, so sibling `[A,A]` and `[A]` do collapse to one.
  - No trimming: CM2 is whitespace-sensitive, so `"A"` and `" A"` stay distinct fragments.
  - A leading `!` is preserved and its group still deduped (`!(A,A)` → `!(A)`).
  - Dedupe runs before the conflict check on each candidate, and now also applies inside a
    top-level `(...)` OR-group (that branch previously returned `input` untouched).
  - `dedupe_tier` is the first **recursive** function in this codebase. The engine builds a
    fresh `ProgramVariables` per call (see `syntax/documentation.html`), so locals should not
    be clobbered across the self-call — but this is reasoned from the docs, **not yet verified
    in-game**. If the two dedupe self-test lines print garbage, shared call scope is the first
    suspect.
