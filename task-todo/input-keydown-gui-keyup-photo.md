# Input QoL: hold key to show GUI, release key to take photo

## Scope / affected files
	FansChat.code
	Hud.code
	settings.code (key binding already lives here)

## Current behaviour
`key1` is a single-shot shutter. `FansChat.code:213`:

	if (chat.Clicked() != null && chat.Clicked() == 0) || key1.WasPressed() || GetEvent("FC.takeNewPhoto") != null

Pressing the key fires the photo immediately with no preview. The player has no way to see
what the game thinks is in frame before committing to the shot.

## Wanted behaviour
- **Key down**: show the photo GUI / focus overlay. No photo taken.
- **Key held**: overlay stays live and updates each frame (focus meter, condition readout).
- **Key up**: take the photo, hide the overlay.

## Task and logic
Replace the `key1.WasPressed()` shutter trigger at `FansChat.code:213` with a
press/hold/release state machine:

- `key1.WasPressed()`  -> set a local `aiming = true`, show the overlay.
- `key1.IsPressed()`   -> while aiming, keep the overlay updating.
- release (aiming was true, `IsPressed()` now false) -> take the photo, `aiming = false`,
  hide the overlay.

CM2 has no `WasReleased()` as far as the current code shows, so derive release from
"`aiming` is true AND `IsPressed()` is false". Verify against the `syntax/` docs before
assuming — if `WasReleased()` does exist, use it and drop the manual edge detection.

Reuse the existing HUD elements rather than building new ones. `Hud.code:31` `focusStatic`
and `Hud.code:42` `focusZoom` are the prototype camera focus meter added in `00cb8d6`; this
task is the natural consumer for them. `VIP_Pool.code:30` and `FansChat.code:839` already
show the `IsPressed()` hold pattern used for debug output — follow that shape.

## Edge cases
- Existing camera cooldown must still apply. Decide whether the cooldown blocks *aiming* or
  only *firing*. Blocking only the fire is friendlier; blocking aim gives clearer feedback.
  Pick one and make the HUD say which.
- The mouse/tap path (`chat.Clicked()`) and the `FC.takeNewPhoto` event path must keep
  working unchanged as instant shutters. Do not route them through the new state machine.
- If the phone GUI is opened while aiming, cancel the aim rather than leaving the overlay
  stuck on.
- A very short tap should still produce a photo. Do not add a minimum hold time.
- Overlay must be hidden on mission end / mod toggle off, or it will persist.

## Verify
- Tap key: photo taken, overlay flashes but does not stick.
- Hold key 3s then release: overlay visible for the whole hold, exactly one photo on release.
- Hold key, open phone, release: no photo, overlay gone.
- Cooldown active: behaviour matches whichever rule was chosen, and the HUD shows it.
