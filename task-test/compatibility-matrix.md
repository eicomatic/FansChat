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
- Rule kinds: `pair`, `members`, `solo` (the old `prefix` kind was refactored to `solo`).
- Negation (`!`) and OR-groups (`(...)`) handled correctly (see header comments).
- Self-test in `FansChat.code` (behind `debugInput`) exercises strings, OR-groups, nested
  groups, negation, and List input.
