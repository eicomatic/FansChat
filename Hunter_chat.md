# Hunter_chat.code

Bridge between FansChat and the **Hunted** mod (by *hacumefetitopikt.com*). Owns the
"Stalker" inbox: taunting messages from hunters, plus the spawn/routing plumbing that sends
a hunter toward the place Manaka's last risky photo was taken.

Hunter integration originally added by *Nn312* in FansChat v14.

Gated behind `_settings.useHunted`.

---

## Threads and listeners

Two independent threads, both self-registering at file scope with a `Global(...) == null`
guard so they survive reload:

```
hunter_chat_thread          -> hunter_chat_main
fanschat_hunter_watch_thread -> fanschat_hunter_watch_main
```

`FansChat.step1` also creates `hunter_chat_thread` with the same guard, so whichever file
loads first wins. (`.code` files load in arbitrary order — see `AGENTS.md`.)

### `hunter_chat_main`
Creates the `"FansChat Inbox"` messenger chat and three **local** listeners:

| listener | reacts to |
|---|---|
| `hunter_chat_listener` | `GetEvent("hunter_warning")` |
| `fanschat_route_new_hunter_listener` | the `fanschat_need_route_hunter` global flag |
| `hunter_hunted_event_listener` | `GetEvent("hunted_hunter_added")` |

### `fanschat_hunter_watch_main`
Creates one **global** listener, `fanschat_hunter_watch_listener`, which handles
`hunted_hunter_added` / `hunted_hunter_removed`. Its entire body is commented-out logging —
it currently does nothing.

---

## Event contract

**Received** (set by `FansChat.photo_Hunted`):

| event | payload | handler |
|---|---|---|
| `hunter_warning` | `position, area, level, anon` | `hunter_chat_listener` — posts a taunt |
| `fanschat_spawn_hunter` | `position, area, level, anon` | `fanschat_spawn_listener` |

**Received** (set by the Hunted mod):

| event | payload | handler |
|---|---|---|
| `hunted_hunter_added` | `source, id, position` | `hunter_hunted_event_listener`, `fanschat_hunter_watch_listener` |
| `hunted_hunter_removed` | list of `{id}` | `fanschat_hunter_watch_listener` |

**Sent** (consumed by the Hunted mod):

| event | payload |
|---|---|
| `hunted_add_hunter` | `source="FansChat", avatar_type="NewMale", position` |

**Globals used as a channel** between listeners:
`fanschat_last_hunter_id`, `fanschat_need_route_hunter`, `fanschat_target_stage`,
`fanschat_target_x/_y/_z` (the last four are written by `FansChat.photo_Hunted`).

---

## Functions

### `get_hunter_area_text(stage)` → String
Maps a stage id to `Tx.Hunter_Area_*`. Falls back to the raw stage string if it is a String,
otherwise `""`. Handles `Residence, Park, StationFront, Mansion, ShoppingMall` — note
`Convenience`, `FashionShop` and `Apart` are **not** mapped and return the raw id.

### `get_hunter_prefix_list(level)` → List
Taunt openers, three tiers (`level <= 1`, `== 2`, `else`). **Returns hardcoded English
strings.** The `Tx.Hunter_Prefix_L*` versions are commented out with the note `# Works`.

### `get_hunter_suffix_list(level, areaName)` → List
Taunt closers, three tiers, each embedding `areaName` by concatenation. Also hardcoded
English; the `Tx.*` versions are commented out with `# Doesn't work`.

### `get_hunter_route_msg_list()` → List
"I'm on my way" lines, from `Tx.Hunter_Route_0..3`.

### `get_hunter_spawn_pos()` → position
Tries up to 12 `GetRandomPosition(minDist)` samples, looking for one between
`hunter_spawnDistAvg/2` (8) and `hunter_spawnDistAvg * 1.5` (24) metres away. Returns the
first hit, else the closest sample, else `_state.Position`.

Called from `FansChat.photo_Hunted`.

---

## Message flow

```
FansChat.photo_Hunted
  └─ SetEvent("hunter_warning", {position, area, level, anon})
       └─ hunter_chat_listener
            ├─ areaName = get_hunter_area_text(stage)
            ├─ p = random(get_hunter_prefix_list(level))
            ├─ s = random(get_hunter_suffix_list(level, areaName))
            └─ chat.Add(p + s, "Left") + sndChatNotify

FansChat.photo_Hunted
  └─ SetEvent("hunted_add_hunter", ...)   [Hunted mod spawns the NPC]
       └─ hunted_hunter_added  ──▶ hunter_hunted_event_listener
                                     sets fanschat_need_route_hunter = true
       └─ next frame ──▶ fanschat_route_new_hunter_listener
                           npc.ClearWaypoints() / AddWaypoint(target) / Stopped(false)
                           chat.Add(random route msg) + sndChatNotify + "MentalAlert"
```

---

## Notes / bugs / questions

### Confirmed bugs

- **`get_hunter_route_msg_list` is defined twice** (lines 64–65 and 67–68). The bodies are
  identical apart from a stray tab inside the second `CreateList`. Since `.code` files are
  merged into one program, one definition silently shadows the other. Delete one.

- **`get_hunter_route_msg_list` never resolves `Tx`.** Unlike its neighbours it has no
  `if Tx == null: Tx = Global("FC.Tx")` preamble. It is called from
  `fanschat_route_new_hunter_listener`, a listener local to `hunter_chat_main`, whose scope
  chain does not include a `Tx`. Result: `Tx.Hunter_Route_*` are all null, and the route
  message posted to the inbox is blank.

- **`_save.lastFanschatHunterSpawn` is never initialised.** `fanschat_spawn_listener` line
  177 does `if _time - _save.lastFanschatHunterSpawn > 3` on the first call, when the field
  is null. `_save.lastHunterMsgTime` *is* initialised at the top of the file — and is then
  never used. The two look swapped.

- **`fanschat_spawn_listener` is never registered.** `hunter_chat_main` creates listeners
  for `hunter_chat_listener`, `fanschat_route_new_hunter_listener` and
  `hunter_hunted_event_listener` only. So the `fanschat_spawn_hunter` event that
  `FansChat.photo_Hunted` fires (line 502, the `rand <= 0.5` branch) **has no handler** —
  roughly half of all non-lowAnon hunter spawns are silently dropped. Either add
  `CreateListenerLocal("fanschat_spawn_listener")` to `hunter_chat_main`, or have
  `photo_Hunted` send `hunted_add_hunter` directly the way the lowAnon path does.

- **Trailing commas in `CreateList`.** Every hardcoded list here ends with `,)`:
  `CreateList("a","b","c",)`. Combined with `p = prefix[RandomInt(0, prefix.Count())]`
  (`RandomInt`'s upper bound is exclusive, so this correctly covers `0..Count-1`), a
  trailing null element would be selectable. Confirm whether CM2 creates a null slot for a
  trailing comma — if it does, this is a source of blank taunts. `FansChat.code` has the
  same pattern in its `get_fanschat_*_list` functions.

### Design / cleanup

- **The localised hunter strings are dead.** 24 `Tx.Hunter_Prefix_*` / `Hunter_Suffix_*`
  keys exist in both `Text_EN.code` and `Text_CN.code` and are bypassed by hardcoded
  English. The blocker is `{AREA}` substitution — the helper `replace_area_tag` is
  referenced in a commented block (line 126) but was never written. See `Text_EN.md`.
  The file even admits it: `# fuck it i'm just gonna put the strings here instead of
  Text_EN for now so that the area works`.

- **`hunter_hunted_event_listener` exists in two versions**, one live (lines 109–117, sets
  the routing flag) and one commented out (lines 120–135, posted arrival/lost messages).
  The commented one is where `Hunter_Lost` and `Hunter_ArrivedNear` were used.

- **`fanschat_hunter_watch_main` / `fanschat_hunter_watch_listener` do nothing.** Every
  statement in the listener body is a comment; the `if res.source == "FansChat"` block at
  line 206 has an empty body. Whether that even parses under CM2's indentation rules is
  worth checking — several other empty-`if` bodies exist in `VIP_Pool.code`.

- **`sndChatNotify` is a cross-file global** defined in `FansChat.code` line 49. Because
  load order is arbitrary, this only works because the reference happens at listener-run
  time rather than at load time. Fragile but fine in practice.

### Questions

- Level thresholds: `get_hunter_prefix_list` uses `<=1 / ==2 / else`, and
  `FansChat.photo_Hunted` produces levels 1–3. But `hunter_chat_listener` defaults `level`
  to **2** when the event omits it. Is a missing level meant to be mid-tier or low-tier?
- `hunter_spawnDistAvg = 16` gives a spawn ring of 8–24 m. Is that tuned, or a first guess?
- `get_hunter_area_text` has no entry for `Convenience` / `FashionShop`, so a taunt sent
  from inside a shop reads "You're at the Convenience, aren't you?". Intentional, or an
  oversight? (`VIP_Pool.get_area_text` *does* cover both.)
