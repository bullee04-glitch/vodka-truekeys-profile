# Making Classic mods work on Tequila's native renderer

**Status: blocked on a Tequila-side compatibility shim.** From the mods side there is
currently no fix: the mods load in native but their hooks are inert, and no native
mod SDK/headers ship in the Tequila install to port against. This document records
the evidence (Tequila 0.7.1, 26 December 2026) and the exact surfaces a shim must
expose so Classic mods work on native unchanged.

## Evidence from the native session log (19:22, main Tequila)

```
tequila_pc::mods: mod loaded mod_name=ViceHook       ...\mods\ViceHook.dll
tequila_pc::mods: mod loaded mod_name=native_input   ...\mods\native_input.dll
tequila_pc::mods: mod loaded mod_name=vise_core      ...\mods\vise_core.dll
tequila_pc::mods: mod left to its plugin host mod_name=vise-luau     ... host=ViceHook.dll
... (vi-emotes-pose, vise-menu, vise-mnk, vise-textures, vise-vfs, NeonWeaponWheel likewise)
tequila_pc::mods: mods summary loaded=3 failed=0 disabled=0
tequila_input::mnk: mouse and keyboard: off (LARP_MNK=0)
```

Loading is not the problem — loader acceptance is identical in both renderers.
The failures are functional:

| Mod | Loads in native? | Works in native? | Evidence / missing piece |
| --- | --- | --- | --- |
| JF `native_input.dll` | Yes | **No — mouse dead** | Built on larp-hle crates; host mnk forced off (`LARP_MNK=0`) but its own input hooks never bind in `tequila_pc`. Needs port to `tequila_input` APIs or a classic-surface shim. |
| VISE `.asi` plugins (luau, menu, mnk, textures, vfs, emotes-pose, NeonWeaponWheel) | Handed to ViceHook host | **No evidence of running** | No `vise.log` produced in the Tequila folder during the native session; plugin hooks target the classic larp_hle host. Needs a ViceHook-compatible ASI host in the native embed or per-plugin ports. The `.asi` files are closed binaries — they cannot be ported from outside. |
| `vise_core.dll` (Luau script host) | Yes | **No evidence of running** | Luau scripts (`web_swing.luau`, `vi_emotes.luau`) depend on it; no script-host log lines in native. |
| TrueKeys (game-folder loader DLL) | Never starts | **No** | No `truekeys-runtime started` lines in the native session (classic shows them at startup). Native embed does not load the title loader DLL from the game folder the way Classic does. |
| Asset/content mods (webswing sounds, emote data, locales) | n/a | **Yes, once hosts run** | Plain files; no ABI involved. |

## Shim surfaces Tequila native needs to expose

One compatibility layer in the native embed would fix every row above at once:

1. **Classic input-action dispatch** — game actions per state (foot/aim/vehicle/
   menu/map/phone) fed from the native MNK bindings file, including the settings
   keys mods already parse (`Enabled`, `MenuMouse`, sensitivities) and the
   `LARP_MNK / LARP_MAP_MOUSE / LARP_MOUSE_CAMERA / LARP_PROMPTS / LARP_CONTROLS`
   environment surface (JF's documented launcher overrides). When JF is present,
   host mnk must either stay on or be replaced by working hooks — forcing
   `LARP_MNK=0` with nothing behind it is the dead-mouse failure above.
2. **Menu focus/click** — hover-to-focus request, click-on-item confirm,
   tab-left/right actions (`GAME_MENU_TAB_LEFT/RIGHT`), wheel row stepping.
   (Behavior spec: [TEQUILA-INTEGRATION.md](TEQUILA-INTEGRATION.md).)
3. **Phone pointer** — focus steps or tap coordinates for the phone UI.
4. **Mod DLL ABI** — document/enforce the entry contract `tequila_pc::mods`
   expects; today DLLs “load” while their hooks silently never bind.
5. **ASI plugin host** — ViceHook-compatible host so existing `.asi` plugins
   (VISE family, NeonWeaponWheel, emotes-pose) run unchanged.
6. **Title loader injection** — load the game folder's loader DLL
   (`amd_fidelityfx_loader_xbox.dll` replacement) as Classic does, for TrueKeys.

## Per-mod porting notes

- **JF PC Native Controls** — source is open (Forgejo `jf-pc-native-controls`,
  `apps/native-mod` on VODKA v0.7.1 larp-hle crates). A native port needs the
  `tequila_pc` / `tequila_input` crates, which are not shipped in the install.
- **VISE `.asi` plugins** — closed binaries; only the shim route (5) makes them
  work on native without their source.
- **TrueKeys** — needs shim item (6) only; the loader itself is renderer-agnostic
  once injected.

## Acceptance tests (native)

- [ ] Mouse look 1:1 in native with JF present; JF **F2** menu opens.
- [ ] Pause-menu tabs and phone rail clickable (JF Touch default).
- [ ] `vise.log` produced; `webswing: fire button seen` appears when swinging.
- [ ] Emotes menu opens; NeonWeaponWheel renders.
- [ ] If the game-folder loader is kept: `truekeys-runtime 0.6.2 started` in the log.

## Interim

Classic remains the mod-compatible renderer. Native is currently suitable for
vanilla runs; expect first-session pipeline-compile hitches (84,184 pipelines
created in the observed native session) until its cache is warm.
