# VODKA + TrueKeys — GTA V-style keyboard and mouse profile

A Windows input profile for GTA VI that gives the game a proper PC (GTA V-style)
keyboard and mouse layout, with a **clickable mouse-driven pause menu**: hover a row
to highlight it, left-click to open it, right-click to go back. Captured from a live
**VODKA 0.9.2 + TrueKeys 0.6.2** session, then re-downloaded from this repo and
**verified working on Tequila 0.7.1** in a separate playground copy.

[Download the profile (ZIP)](https://github.com/bullee04-glitch/vodka-truekeys-profile/archive/refs/heads/main.zip)

## Why this profile was created

Three concrete problems led to it:

1. **Wrong movement mapping on stock/console-style bindings.** With the game's
   Default control scheme, the classic PC expectations were swapped — **Shift
   jumped and Ctrl sprinted**. The GTA V layout needs the Classic scheme
   (sprint = A button, jump = X button, crouch = left stick), as in the
   [BisectHosting GTA V controls guide](https://www.bisecthosting.com/blog/gta-v-controls-guide-pc-playstation-xbox-keyboard-mouse-gamepad)
   this profile follows: Shift sprint, Space jump, Ctrl crouch.

2. **Mouse look without clickable menus.** VODKA/Tequila's built-in mouse support
   captured mouse look and even highlighted menu items on hover, but **left-click
   did not confirm the highlighted item** — in gameplay left-click is the right
   trigger (attack), so menu clicks were routed to the wrong action. Pressing Enter
   worked as a workaround, but mouse users expect to click what they hover.

3. **A fragile one-off local setup.** The workaround that finally worked end to end
   was a specific combination of files on one machine. This repo captures those
   exact files so the setup is reproducible, shareable, and restorable — and so it
   could be tested from a clean download in a separate Tequila playground instead
   of trusting local copies.

How it solves them: TrueKeys binds each key to the game's own actions per state
(on foot, aiming, vehicle, menu, map). In the `[menu]` state, left-click is sent as
the native accept key (Space) **only over a focused item**
(`menu_click_on_item = true`), right-click goes back, and the wheel moves one row
per notch. The bundled `bindings.ini` has `Enabled = 0` so the host's own
keyboard/mouse mapper stays off and does not fight TrueKeys.

## Tested

- **VODKA 0.9.2 + TrueKeys 0.6.2** — live session, 26 December 2026. TrueKeys
  reported `version 0.6.2`, `loads 1`, `problems 0`, and read `truekeys.ini` with
  0 problem lines. The VODKA launcher detected the TrueKeys files and selected
  game-window mouse input (`LARP_MOUSE_RAW_THREAD=0`) for that launch.
- **Tequila 0.7.1** — same day, in a separate playground copy with its own
  data/cache (stock bindings and loader backed up for rollback). Movement, mouse
  look, pause-menu hover + left-click select, right-click back, and map
  click/drag/zoom all worked (Classic renderer). See [TEQUILA-INTEGRATION.md](TEQUILA-INTEGRATION.md)
  for install steps and the implementation spec for Tequila's developer, and
  [NATIVE-COMPAT.md](NATIVE-COMPAT.md) for what the native renderer still needs
  before Classic mods (JF, VISE, TrueKeys) can run there.

## What's in this repo

This repo contains settings only — no game files and no binaries.

| File | Role |
| --- | --- |
| `truekeys.ini` | **The active profile.** Keyboard/mouse bindings per state (foot, aim, vehicles, menu, map, phone, weapon wheel), native camera settings, and the menu mouse behavior below. |
| `bindings.ini` | Snapshot of the host bindings file with `Enabled = 0`, so the host mapper is off and TrueKeys handles input. Its comments describe the older Classic mapper layout it replaced. |
| `controls.ini` | Optional backup of an older Classic profile from the VODKA data folder. The session log confirmed TrueKeys read `truekeys.ini`; it did not confirm a role for `controls.ini`. |

The TrueKeys 0.6.2 runtime itself (loader DLL and `input_icons_truekeys.gfx`) is
not in this repo; install it from your TrueKeys distribution as described in
[TEQUILA-INTEGRATION.md](TEQUILA-INTEGRATION.md) / the restore steps below.

## Restore the profile (VODKA)

1. Close the game and back up your current INI files. Have TrueKeys 0.6.2 installed
   for VODKA first.
2. Copy `truekeys.ini` into the **game folder**, next to `game_scarlett_master.exe`.
   Preserve repeated key names when editing it — the same key legitimately appears
   in several states.
3. In the `bindings.ini` selected by your VODKA launcher, set `Enabled = 0` to let
   TrueKeys handle input (or use the bundled `bindings.ini` snapshot in its place).
4. Start the game through VODKA and check `truekeys-status.txt` in the game folder
   shows `version 0.6.2` and `problems 0`.

**Controller users:** `host_pad = ignore` drops controller input so keys act only
as this file says. Change it to `auto` to allow switching between controller and
keyboard/mouse — that changes the captured behavior.

## Controls at a glance

| Context | Input | Action |
| --- | --- | --- |
| On foot | Left Shift / Space / Left Ctrl | Sprint / jump / crouch |
| On foot | Up arrow / hold Left Alt / O | Phone / character selector / heavy melee |
| Camera | Move mouse / hold right mouse | Look / aim |
| Pause menu | Hover, then left-click | Highlight, then confirm the item under the cursor |
| Pause menu | Wheel / Enter / right-click | Move one row / confirm / back |
| World map | Left-click / drag / wheel | Set waypoint / pan / zoom |
| World map | Middle-click | Add marker |
| Vehicle | E | Horn |

The `[mouse]` section sets `camera = native`, sensitivity `1.0`, aim multiplier
`0.7`, vehicle multiplier `1.0`, zoom scaling on, and vehicle auto-centering off.
It enables `menu_cursor`, `menu_hover`, `menu_click_on_item` and `confine_cursor`.
The `[menu : -]` section maps left-click to Space (accept) and right-click to
Left Ctrl (back) **in menu state only** — binding left-click to accept globally
would also fire while aiming/shooting in gameplay.

## Quick check

Open the pause menu, hover over **Settings**, left-click it, then right-click to
return. On the map, check that a short click places a waypoint and a drag pans.
If hover works but clicks do nothing, check `truekeys-status.txt` and the launcher
log for `truekeys.ini read (0 problem lines)` — and that the host `bindings.ini`
really has `Enabled = 0` with the TrueKeys loader installed.

To roll back, close the game and restore the files you backed up.

## Credits

The profile uses the TrueKeys 0.6.2 configuration with local changes dated
16 December 2026: ignore host pad input, clear the pressure key, move phone to
Up and horn to E, and assign O and Left Alt to heavy melee and character
switching. The [GPL v3 license](LICENSE) is included from the TrueKeys
distribution. The older profiles retain their control-guide credits.
