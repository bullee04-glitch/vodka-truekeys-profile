# Using / merging this profile with Tequila

**Status: tested and working on Tequila 0.7.1** (26 December 2026), in a separate
Tequila playground copy with its own data/cache. Movement, mouse look, pause-menu
hover + left-click select, right-click back, and map click/drag/zoom all worked.

This file is for two audiences: players who want the setup in Tequila today, and the
Tequila developer who wants to implement the same behavior natively in the next
Tequila version.

## 1. For players: install it in Tequila

You need TrueKeys 0.6.2 (the runtime this profile was captured with). The GitHub repo
contains the INI files only — no game files, no binaries.

| File from this repo | Copy it to |
| --- | --- |
| `truekeys.ini` | your game folder, next to `game_scarlett_master.exe` |
| `bindings.ini` | the bindings file your Tequila launcher uses (this copy has `Enabled = 0`, so TrueKeys handles input) |
| `controls.ini` | `<Tequila data folder>/7952987A/` (optional backup profile) |

Plus the TrueKeys runtime in the game folder (from your TrueKeys 0.6.2 install, not
from this repo):

- `truekeys.dll` → `game folder\amd_fidelityfx_loader_xbox.dll`
  (back up the original DLL first, e.g. as `.bak-stockraw`)
- `input_icons_truekeys.gfx` → `game folder\`

Then launch through Tequila's **Play**. Check `truekeys-status.txt` in the game
folder shows `version 0.6.2` and `problems 0`.

To roll back: restore the backed-up DLL and your previous `bindings.ini`.

**Controller users:** `host_pad = ignore` drops controller input so keys act only as
bound. Change it to `auto` in `truekeys.ini` to allow switching between controller
and keyboard/mouse. That changes the captured behavior.

## 2. For the Tequila developer: implement it natively

### The gap this profile fills

Tequila's menu mouse already hooks hover-to-select (its log prints
`menu mouse: hover-to-select on the title's menus hooked`), and hover highlights the
item. But left-click then does nothing in the pause menu, because in gameplay
`Mouse1` is bound to RT/attack. In menu state the click must act as confirm instead.

TrueKeys solves this with state-dependent bindings plus a click-on-item gate. That is
the whole feature — everything below is the exact behavior/settings used.

### Required behavior

1. **Hover-to-focus in menus.** The item under the mouse gets the menu focus
   highlight. (`menu_hover = true`)
2. **Click-on-item confirm.** A left click confirms only when the pointer is over a
   selectable item; clicks elsewhere do nothing. In gameplay the same button still
   attacks. (`menu_click_on_item = true`)
3. **Menu cursor.** Show the Windows cursor in menus and let it move; restore the
   center-locked mouse look when the menu closes. (`menu_cursor = true`,
   `confine_cursor = true`, `menu_pointer_speed = 1.0`)
4. **Back / wheel in menus.** Right click = back, wheel = one row per notch,
   Enter = confirm. (snippet below)
5. **Map.** Short click sets a waypoint/destination, drag pans, wheel zooms at the
   pointer, middle click adds a marker. Click-vs-drag threshold is 30 mouse counts;
   pan speed 300 px/s. (`map_click_slop`, `map_pan_speed`)
6. **Native camera.** Mouse goes straight into the camera look input (1:1, no stick
   ramp), with the multipliers below. (`camera = native`)

### Exact settings this profile uses

From `truekeys.ini` `[mouse]`:

```ini
camera = native
sensitivity = 1.0
aim_sensitivity = 0.7
vehicle_sensitivity = 1.0
invert_y = false
zoom_scale = true
wheel_sensitivity = 1.0
vertical_sensitivity = 1.0
vehicle_auto_center = off
menu_hover = true
menu_click_on_item = true
menu_cursor = true
confine_cursor = true
menu_pointer_speed = 1.0
phone_navigation_sensitivity = 0
```

From `[options]`:

```ini
host_pad = ignore
map_pan_speed = 300
map_click_slop = 30
map_drag_invert = off
map_wheel_invert = off
```

Menu-state bindings (`[menu : -]`), i.e. how clicks must be routed while a menu,
the map, or a cutscene is open:

```ini
Esc = key:LCtrl         # back (Ctrl is the native back key)
Backspace = key:LCtrl
Mouse2 = key:LCtrl
Enter = key:Space       # accept (Space is the native accept key)
Mouse1 = key:Space     # over an item (see menu_click_on_item)
WheelUp = key:Up        # one row up / down per notch
WheelDown = key:Down
```

Map-state additions (`[map : -]`):

```ini
Mouse3 = key:R          # add a marker (X)
Mouse4 = key:F13        # previous tab (LB)
Mouse5 = key:E          # next tab (RB)
```

### Suggested minimal implementation in Tequila terms

No new subsystem needed — this fits the existing mnk/mouselook modules:

- Keep the existing `MenuMouse = 1` toggle.
- Add `MenuClickOnItem = 1` (default on), `MenuCursor = 1`, `ConfineCursor = 1`.
- In menu/map state only: route a Mouse1 **tap** to confirm when the pointer is over
  the focused item (native Space / `FRONTEND_ACCEPT`), Mouse2 to back
  (`FRONTEND_CANCEL`), and wheel notches to menu up/down. Outside menus, leave
  Mouse1 = RT and Mouse2 = LT untouched.
- In menus: show + confine the Windows cursor to the game window; on close,
  recenter/lock for mouse look.
- Map: reuse the click-vs-drag slop (30 counts) to distinguish waypoint clicks from
  pans; zoom the wheel at the pointer.

### Acceptance tests

- [ ] Pause menu: hover highlights **Settings**, left click opens it, right click returns.
- [ ] Pause menu: wheel moves one row per notch; Enter confirms.
- [ ] Map: short click places a waypoint, drag pans, wheel zooms at pointer,
      middle click adds a marker.
- [ ] Gameplay unchanged: left click still attacks, right click still aims,
      Shift sprint / Space jump / Ctrl crouch.
- [ ] Closing any menu restores center-locked mouse look.
- [ ] `truekeys-status.txt`-equivalent health check reports 0 problems (if the
      external plug-in path is kept).

## Notes

- The profile INI files are from the TrueKeys 0.6.2 distribution (GPL-3.0, see
  `LICENSE`). The behavior and setting values above are described so they can be
  implemented independently in Tequila's own code.
- This was verified on Tequila 0.7.1 (Classic renderer, own data/cache copy). The
  earlier "hover selects but click does nothing" behavior on stock Tequila bindings
  is exactly the gap in section 2.
