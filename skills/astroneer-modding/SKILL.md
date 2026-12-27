---
name: astroneer-modding
description: >
  Guide Astroneer UE4SS Lua mods installed as loose folders: install UE4SS,
  drop a mod folder into the ue4ss Mods dir, enable it via enabled.txt or mods.txt.
  No .pak, no repak, no metadata.json, no AstroModLoader required.
metadata:
  version: "0.2.0"
  baseline: >-
    skills/refs/astroneer-modding/SKILL.md is the unsquashed original. Amend this
    file first, then squash it into skills/astroneer-modding/SKILL.md and re-measure
    against the budget in the repository README. This file carries no budget of its own.
---

# Astroneer Modding (loose UE4SS Lua mods)

Guide Astroneer modding with UE4SS Lua scripts installed as loose folders — no
`.pak` files, no repak, no `metadata.json`, no AstroModLoader. Use this skill when
the task creates, edits, enables, or reloads Astroneer UE4SS Lua mods.

The upstream `astroneermodding` repo covers `.pak`-based mods via AstroModLoader;
that workflow is intentionally out of scope here. This skill documents the loose
UE4SS mod layout instead, sourced from the UE4SS documentation and Astroneer UE4SS
setup notes.

## Use when

- Creating or editing an Astroneer UE4SS Lua mod as a loose folder.
- Installing UE4SS for Astroneer and configuring it for version 4.27.
- Enabling a UE4SS Lua mod via `enabled.txt` or `mods.txt`.
- Reloading Lua edits without restarting the game (hot reload).

## Do not use when

- The task packs `.pak` files, writes `metadata.json`, or uses AstroModLoader /
  AutoIntegrator. Read `skills/astroneer-modding/astroneermodding/docs/` (if you
  have dumped that repo) for that workflow instead.
- The task touches Unreal Engine code or blueprint mods via ModdingKit.

## Prerequisites

1. Install UE4SS for Astroneer: extract the UE4SS v3 experimental build into
   `<Astroneer install>\Astro\Binaries\Win64\` (next to `Astro.exe` / `UE4SS.dll`).
   The experimental build creates a `ue4ss\` folder beside the executable.
2. Open `ue4ss\UE4SS-settings.ini` and set the engine version override:
   `[EngineVersionOverride] MajorVersion = 4, MinorVersion = 27`.
   Astroneer runs UE 4.27; without this override UE4SS may not attach.
3. Launch the game once so UE4SS initializes its `ue4ss\Mods\` folder.

## Where mods go

UE4SS loads loose mods from its `Mods` folder, created next to `UE4SS.dll`:
`<Astroneer install>\Astro\Binaries\Win64\ue4ss\Mods\`

The path can be redirected with `ModsFolderPath` in `UE4SS-settings.ini`
(default: `<dll directory>/Mods`).

## Mod layout

Each mod is its own folder under `Mods\`:

```
ue4ss\Mods\
    <ModName>\
        enabled.txt
        Scripts\
            main.lua
```

- `enabled.txt` — an empty file in the mod root; newer UE4SS versions enable the
  mod automatically when present.
- `Scripts\main.lua` — entry point; UE4SS runs it when the mod loads.
- Optional: additional `.lua` files beside `main.lua`, loaded with `require`.

For older UE4SS versions without `enabled.txt`, enable via `ue4ss\Mods\mods.txt`:
add a line `ModName : 1` (enable) or `ModName : 0` (disable). `mods.txt` is read
only at game startup.

## Shared libraries

UE4SS exposes a shared `ue4ss\Mods\shared\` folder (e.g. `shared\Types.lua` for
API type definitions in development builds). A mod can drop its own libraries into
`Mods\<ModName>\shared\` next to its folder; they load for every enabled mod.
Only one copy of a shared file may exist — the last enabled mod's copy wins.

## Developing

1. Write or edit `Scripts\main.lua` in your mod folder.
2. Save, then reload: press `Ctrl+R` in-game if hot reload is enabled
   (`EnableHotReloadSystem` in `UE4SS-settings.ini`), otherwise restart the game.
3. Check the UE4SS console / log for Lua errors, syntax errors, and failed
   `require`s.

## Working with sources

- UE4SS Lua mod guide: https://docs.ue4ss.com/guides/creating-a-lua-mod
- General UE4SS mod layout: https://modding.wiki/en/UnrealEngineModdingGuides/CreatingLuaModsWithUE4SS
- Astroneer UE4SS install notes: Nexus Mods Astroneer "Mod installation (manual)"

The dumped `astroneermodding` repo is not required for this workflow and is not
kept in `skills/astroneer-modding/`.
