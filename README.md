# VODKA + TrueKeys keyboard and mouse profile

This is the profile I used on Windows with **VODKA 0.9.2 and TrueKeys 0.6.2**. In the pause menu, hover over a row to highlight it, then left-click to open it. Right-click goes back. In gameplay, the same buttons fire and aim.

**Tested and working on Tequila 0.7.1** (26 December 2026): verified in a separate Tequila playground copy with its own data/cache — movement, mouse look, pause-menu hover + left-click select, right-click back, and map click/drag/zoom all worked. The playground's stock bindings and loader were backed up for rollback.

[Download the profile (ZIP)](https://github.com/bullee04-glitch/vodka-truekeys-profile/archive/refs/heads/main.zip)

## Restore the profile

1. Close the game and back up your current INI files. Have TrueKeys 0.6.2 installed for VODKA first. The ZIP contains settings only.
2. Copy [truekeys.ini](truekeys.ini) into the **game folder**, next to `game_scarlett_master.exe`. This file contains the active keyboard, camera, menu, map, vehicle and weapon wheel controls. Preserve repeated key names when editing it.
3. In the `bindings.ini` selected by your VODKA launcher, set `Enabled = 0` to let TrueKeys handle input. For the exact snapshot, use [bindings.ini](bindings.ini) in its place. The Classic layout comments in that file describe the disabled VODKA mapper.
4. Start the game through VODKA. The launcher detected TrueKeys and selected game-window mouse input (`LARP_MOUSE_RAW_THREAD=0`) in the captured session. Check for a freshly updated `truekeys-status.txt` in the game folder showing `version 0.6.2` and `problems 0`.

[controls.ini](controls.ini) is an optional backup from `<VODKA data folder>/7952987A/`. It contains an older Classic profile. The session log confirmed that TrueKeys read `truekeys.ini`; it did not confirm a role for `controls.ini`.

**Controller users:** `host_pad = ignore` drops controller input. To allow switching devices, change it to `auto`. That changes the captured behavior.

## Use with Tequila

Tested and working on **Tequila 0.7.1**. Full player install steps and a developer implementation spec — the exact menu click-on-item, hover, cursor and map settings, plus acceptance tests — are in [TEQUILA-INTEGRATION.md](TEQUILA-INTEGRATION.md), written so the behavior can be merged into the next Tequila version natively.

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

The `[mouse]` section sets `camera = native`, sensitivity `1.0`, aim multiplier `0.7`, vehicle multiplier `1.0`, and vehicle auto-centering off. It enables `menu_cursor`, `menu_hover`, `menu_click_on_item` and `confine_cursor`. The `[menu : -]` section maps left-click to Space (accept) and right-click to Left Ctrl (back). Binding left-click to accept globally would also affect gameplay.

## Quick check

Open the pause menu, hover over **Settings**, left-click it, then right-click to return. On the map, check that a short click places a waypoint and a drag pans. If hover works but clicks do nothing, check the TrueKeys status file and the VODKA launch log for `truekeys.ini read (0 problem lines)`.

This snapshot comes from a working VODKA session on 26 December 2026 and was then verified working on Tequila 0.7.1 the same day. To roll back, close the game and restore the files you backed up.

## Credits

The profile uses the TrueKeys 0.6.2 configuration with local changes dated 16 December 2026: ignore host pad input, clear the pressure key, move phone to Up and horn to E, and assign O and Left Alt to heavy melee and character switching. The [GPL v3 license](LICENSE) is included from the TrueKeys distribution. The two older profiles retain their control guide credits.
