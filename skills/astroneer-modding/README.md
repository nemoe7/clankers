# Astroneer Modding Skill

Human overview for `skills/astroneer-modding/SKILL.md`. Agent-facing instructions live in SKILL.md. This file is for you.

## What the skill does

Reference for Astroneer UE4SS Lua mods: /Script/Astro. classes and functions you can hook from Lua (NotifyOnNewObject, RegisterHook, StaticFindObject, FindObject, UEHelpers). Content comes from a Ctrl+J object dump of Astroneer.

## What you must do

1. Install UE4SS v3 experimental for Astroneer into `<Astroneer install>\Astro\Binaries\Win64\` (next to `UE4SS.dll` / `Astro-Win64-Shipping.exe`).
2. In `ue4ss\UE4SS-settings.ini`, set `[EngineVersionOverride] MajorVersion = 4, MinorVersion = 27`.
3. Launch the game once so UE4SS initializes its `ue4ss\Mods\` folder.

## Dumping game data (user action, agents cannot run Astroneer)

Press `Ctrl+J` in-game (default object-dumper keybind). The dumper writes `UE4SS_ObjectDump.txt` next to `UE4SS.dll`:

`<Astroneer install>\Astro\Binaries\Win64\UE4SS_ObjectDump.txt`

Alternative: enable `GuiConsoleEnabled = 1` under `[Debug]` in `UE4SS-settings.ini`, restart, open the GUI console (`~` tilde or `F10`), type `dumpobjects`.

For a fuller dump set `LoadAllAssetsBeforeDumpingObjects = 1` under `[ObjectDumper]`. Warning: multiple gigabytes of memory. Can crash if you play past the main menu after dumping.

The dump is large (~100k+ lines for Astroneer). Place it at `skills/astroneer-modding/references/UE4SS_ObjectDump.txt` so this skill's reference section can be regenerated from it.

## Working with sources

- UE4SS Lua mod guide: <https://docs.ue4ss.com/guides/creating-a-lua-mod>
- General UE4SS mod layout: <https://modding.wiki/en/UnrealEngineModdingGuides/CreatingLuaModsWithUE4SS>
- Astroneer UE4SS install notes: Nexus Mods Astroneer "Mod installation (manual)"
- UE4SS object dumper docs: <https://docs.ue4ss.com/feature-overview/dumpers.html>
