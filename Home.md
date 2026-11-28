> Generated from [`docs/internals/README.md`](https://github.com/Masacaai/MSMR-Modding/blob/main/docs/internals/README.md) in the repository. Do not edit this page here; change the file and the wiki is rebuilt.

# Game internals: the Spider-Man Remastered 4.0630.0.0 reference

This is the repository's reverse-engineering reference: how the game's engine works, as far as it has been worked out, written so
a modder (or an agent) can look a system up without knowing which mod found it. Everything comes from reading the game's executable,
its asset archives and memory, plus testing in game. All addresses are `Spider-Man.exe`-relative RVAs (`exe+RVA`; ImageBase
`0x140000000`) and **valid for build 4.0630.0.0 only**. The same pages are published, generated, on the project's GitHub Wiki
(see [../MAINTAINING_DOCS.md](https://github.com/Masacaai/MSMR-Modding/blob/main/docs/MAINTAINING_DOCS.md)); this folder is the source of truth.

**Confidence tags.** `[verified]` / `[V]`: tested in game. `[RE]`: read from disassembly, not exercised, or only partly. `[I]`: inferred.
`[?]`: unknown or a guess. Keep them honest when you extend a page. How things are found: [../REVERSE_ENGINEERING.md](Reverse-engineering-guide).
Raw, regenerable dumps (types, enums, events, messages, component types, script nodes): [`../../recon/`](https://github.com/Masacaai/MSMR-Modding/blob/main/recon/README.md).

## Find it by system

| I want to know about... | Read |
|---|---|
| How a script DLL gets into the game, hooking the per-frame tick, running on the game thread | [loading-and-game-thread](Loading-and-game-thread), [natives-first-pass](Natives-first-pass) |
| Entities, components, handles; spawning and deleting actors; sync objects | [entities-and-spawning](Entities-and-spawning) |
| Asset ids, the toc and archives, models, texture streaming, memory limits | [assets-and-archives](Assets-and-archives) |
| Enemy AI, aggro, health, damage, boss phases | [combat-and-ai](Combat-and-ai), [hero-abilities-gadgets-and-combat-events](Hero-abilities-gadgets-and-combat-events) |
| The hero: ability locks, macro states, gadgets and the wheel, ammo, death and respawn, saving | [hero-abilities-gadgets-and-combat-events](Hero-abilities-gadgets-and-combat-events), [crime-director-chases-and-script-nodes](Crime-director-chases-and-script-nodes) |
| Disabling web moves; after-images and decoys (Echoes of Time, Disable Webs) | [web-moves-and-afterimages](Web-moves-and-afterimages) |
| Inventory, perks, suit powers and mods | [inventory-and-perks](Inventory-and-perks) |
| UI: Scaleform movies, the HUD, pause menu, Settings tabs, panels and what each accepts | [ui](UI), [ui-recordings](UI-recordings) |
| Restyling the interface with asset packages: movies, fonts, maps, icons, world markers, the activity circle | [hud-assets](Hud-assets) |
| Time, camera, input (every device, the action layer) | [camera-time-and-input](Camera-time-and-input) |
| Lighting modes, atmospheres, sky, sun, fog, weather (Manhattan Skies) | [lighting-and-atmosphere](Lighting-and-atmosphere), [atmosphere-and-menu-recon-log](Atmosphere-and-menu-recon-log) |
| Levels, zones, mission and checkpoint loading, the script-graph runtime, the crime director, chases | [world-and-levels](World-and-levels), [crime-director-chases-and-script-nodes](Crime-director-chases-and-script-nodes) |
| Music, customization | [music-and-customization](Music-and-customization) |
| The 2018 E3 start screen | [start-screen](Start-screen) |
| The game's reflection tables (types, enums, events, messages) and the tool that reads them | [reflection-tables](Reflection-tables) |
| Crashes and hangs seen so far, with their causes | [crashes](Crashes) |
| Hero current state, mission system, time-scale channels, localization, nav queries, nodegraph format, engagement, districts, saves, the wheel's ActionScript (second static pass) | [systems-map](Systems-map) |
| What is deliberately not known yet | [unknowns](Unknowns) |

Pages named `*-recon-log` or `ui-recordings` keep the order the work happened in (parts, recordings); the topic pages are organized by system.

## Every page and its sections

The block below is generated (`python tools/docs/gen_internals_index.py`); do not edit it by hand.


