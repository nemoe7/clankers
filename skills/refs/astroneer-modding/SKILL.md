---
name: astroneer-modding
description: >
  Guide Astroneer modding: content mods via repak/UAssetGUI with metadata.json and
  {PRIORITY}-{MOD ID}-{VERSION}_P.pak naming, plus Lua mods via UE4SS.
  Requires local copies of gh/AstroTechies/astroneermodding inside the skill directory.
metadata:
  version: "0.1.0"
  baseline: >-
    skills/refs/astroneer-modding/SKILL.md is the unsquashed original. Amend this
    file first, then squash it into skills/astroneer-modding/SKILL.md and re-measure
    against the budget in the repository README. This file carries no budget of its own.
---

# Astroneer Modding

Guide Astroneer modding. Use this skill when the task creates, edits, packs, or
installs Astroneer mods, or reviews a mod against the house modding standards.

This skill does not contain the upstream sources itself. Before it can be used, pull
gh/AstroTechies/astroneermodding and gh/AstroTechies/ModdingKit into
skills/astroneer-modding/ yourself. All workflow details, standards, and examples live
in those two repos; this file summarizes them and points at their locations.

## Use when

- Creating a content mod that overrides cooked game assets (.uasset / .uexp pairs).
- Packing, naming, or installing a mod .pak file.
- Writing metadata.json per the metadata v2 standard.
- Adding a Lua mod via UE4SS.

## Do not use when

- The task touches no Astroneer mods or modding tooling.
- You need authoritative wording on the standards themselves; read the source docs in
  skills/astroneer-modding/astroneermodding/docs/ instead.
- The user has not pulled the two upstream repos into skills/astroneer-modding/.

## Prerequisites

1. Pull gh/AstroTechies/astroneermodding into skills/astroneer-modding/astroneermodding/.
   The directory is gitignored in this repo; installers must pull it themselves.

## Content mods (repak + UAssetGUI + Modloader)

Source: skills/astroneer-modding/astroneermodding/docs/guides/basicSetup.rst and
basicModding.rst.

1. Create a workspace folder (for example AstroneerModding in Documents) on a drive
   with at least 10 GB free; reserve another 30 GB if you will also use Unreal Engine.
2. Install repak (pre-built v0.2.2 bundle linked from basicSetup.rst) and UAssetGUI
   (atenfyr/UAssetGUI releases).
3. Extract the game files: copy pakchunk0-WindowsNoEditor.pak from the Astroneer
   install (default
   C:\Program Files (x86)\Steam\steamapps\common\ASTRONEER\Astro\Content\Paks) into a
   GameFiles folder, then unpack it with repak.
4. Create your mod folder:
   <workspace>\<ModName>\<000-ModID-0.1.0_P>\ with metadata.json at its root.
   Keep both files of every asset pair (.uasset + .uexp) together under the mirrored
   Astro\Content\... structure inside your mod folder. Never edit files in GameFiles
   directly.
5. Open the copied .uasset in UAssetGUI, select engine version 4.27, edit, press
   Ctrl+S. Ignore .bak files.
6. Pack: right-click the <000-ModID-0.1.0_P> folder, Send to >
   Repack folder with repak, producing <000-ModID-0.1.0_P.pak>.
7. Install: drag the .pak onto the Modloader window and enable it. Verify in-game.

## Lua mods via UE4SS

Source: skills/astroneer-modding/astroneermodding/docs/guides/faq.rst (UE4SS Questions).

UE4SS (Unreal Engine 4/5 Scripting System) runs Lua scripts at runtime in Astroneer.
Use it for properties and functions inaccessible to blueprints, engine hooks, or
things blueprints cannot do (file access, internet access). A common strategy is UE4SS
for hooks and property access, with blueprints carrying the bulk of the logic.

1. Set enable_ue4ss: true in metadata.json.
2. Put your Lua script in the .pak at UE4SS\Scripts\main.lua, with the UE4SS
   directory at the pak root. For C++ mods, put the .dll at UE4SS\dlls\main.dll
   inside the pak.
3. UEHelpers.lua and AstroHelpers.lua shared libraries come automatically from
   AstroModLoader Classic and AutoIntegrator-based loaders.

Warning: UE4SS mods load only under AstroModLoader Classic and AutoIntegrator-based
loaders (AutoIntegrator, Vortex Mod Manager). astro_modloader (Rust) does not support
them, and a mod with enable_ue4ss set fails to load under it.

## metadata.json (schema v2)

Source: skills/astroneer-modding/astroneermodding/docs/standards/metadatav2.rst.

Place metadata.json at the mod root, UTF-8 without BOM. Required fields:
- schema_version: 2
- name: display name
- mod_id: must match the ID in the mod file name exactly
- version: three numbers, e.g. 0.1.0

Common optional fields: author, description, game_build, sync ("none", "server",
"client", "serverclient"; default "serverclient"), homepage, enable_ue4ss, download,
integrator, dependencies.

## Mod .pak file names

Source: skills/astroneer-modding/astroneermodding/docs/standards/pakFile.rst.

Names MUST follow {PRIORITY}-{MOD ID}-{VERSION}_P.pak, in that order:
- {PRIORITY}: exactly 3 digits; most mods use 000 or 001; 800- and 900-level priorities
  are reserved and MUST NOT be used by regular mods.
- {MOD ID}: alphanumeric ASCII plus periods only; no hyphens, underscores, or spaces;
  upper camel case recommended.
- {VERSION}: exactly three numbers separated by periods (semver recommended).
- _P suffix: required; marks the pak as a patch that loads after base game paks.

Example: 000-TutorialMod-0.1.0_P.pak.

## Working with the sources

Read the full wording in the dumped repos rather than quoting from memory:

- Workflow guides: skills/astroneer-modding/astroneermodding/docs/guides/
- Standards (metadata v2, pak file names, index files):
  skills/astroneer-modding/astroneermodding/docs/standards/

The repo lives in skills/astroneer-modding/ because you pulled it there; this skill
points at it and never duplicates its docs.
