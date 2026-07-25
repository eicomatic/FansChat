# Hud.code

On-screen text overlay, independent of the Messenger chat window. One thread, `fc_hud`,
exposing three methods that `FansChat.code` calls through its thread handle
(`hud.Chat_Add(...)`, `hud.Info_Add(...)`, `hud.Chat_Clear()`).

Added in the "HUD mvp" commit; still minimal.

---

## `fc_hud` thread

### Timing constants
| Name | Value | Applies to |
|---|---|---|
| `chat_fadein` / `chat_duration` / `chat_fadeout` | 0.1 / 3.0 / 0.3 | chat lines |
| `info_fadein` / `info_duration` / `info_fadeout` | 0.1 / 2.0 / 0.1 | info banner |
| `chat_spacing` | 0.1 | **unused** |
| `chat_scrollspeed` | 0.1 | **unused** |

### Text objects

**`info`** — a single centred banner. Size 25, anchor (0.5, 0.1), width 830, pink face
(`Color(1,0,0.5)`) with a black outline and a white underlay, on the front layer.

**`chats`** — a ring of **5** Text objects. Size 18, anchored top-left at (0.1, 0.3),
width 830, dark outline, black underlay. `chat_index` cycles through them.

### `hud_updater = CreateListener("hud_update")`
Registered, but `hud_update` is a stub (`dummy = true`). Placeholder for per-frame work.

---

## Methods

### `Chat_Add(text [, color])`
Appends `text` to the next Text object in the ring and advances `chat_index`.
`color` defaults to opaque white. Callers: `FansChat.step1` (fan count),
`FansChat.photo_Hunted` (risk-zone message), `FansChat.chatoutput` (any entry whose
`hud` field is `"chat"` or `"hunter"`).

### `Chat_Clear()`
Clears all five Text objects. **Not called anywhere.**

### `Info_Add(text)`
Appends to the centre banner. Callers: `FansChat.step1`, `FansChat.photo_Hunted`,
`FansChat.scorePhoto` (VIP completion), `FansChat.chatoutput` (default branch).

---

## Notes / bugs / questions

- **Chat lines march sideways, not down.** `Chat_Add` does
  `chats[i].SetAnchor(0.1 + i/10, 0.3)`. With `i` cycling 0..4 the anchor x goes
  0.1 → 0.5 while y stays 0.3, so five consecutive messages appear in a diagonal-free
  horizontal row across the middle of the screen, overlapping (each is 830 px wide). This
  is almost certainly meant to be `SetAnchor(0.1, 0.3 - i/10)` or similar — the unused
  `chat_spacing = 0.1` constant is the giveaway. **This is the most visible bug in the
  file.**

- **`fc_hud` is started twice.** `FansChat.code` line 41 does `hud = CreateThread("fc_hud")`
  at global scope, and line 109 does it *again* inside `mainThread`. The first thread's
  six Text objects are never referenced afterwards but stay alive, so there is a permanent
  set of orphaned overlay objects. Only the `mainThread`-local `hud` receives calls.
  Delete the line-41 one (or make it the shared instance via `Global(...)`).

- **No overflow handling.** With five slots and a 3-second duration, more than five chat
  lines inside 3 seconds silently overwrite the oldest — `Text.Add` appends to whatever is
  already fading on that slot.

- `hud_update` listener does nothing. Either give it the fade/scroll behaviour the unused
  constants imply, or drop the listener.

- **Question:** was the ring of 5 supposed to be a scrolling log (hence `chat_scrollspeed`),
  with each slot holding one line at a fixed y? If so the fix is anchor-y per index plus
  clearing the slot before `Add`.

- The commented-out `hud_chat` block in `FansChat.mainThread` (lines 111–119) is the
  predecessor of this file and can be deleted.
