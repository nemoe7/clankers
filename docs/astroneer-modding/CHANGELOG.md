# Astroneer Modding Skill

## 2026-12-27

### Added
- New skill `astroneer-modding`: loose UE4SS Lua mods for Astroneer — no .pak, no repak, no metadata.json, no AstroModLoader.
- UE4SS install (experimental v3 into Astro\Binaries\Win64\), engine version override 4.27, mod layout (enabled.txt + Scripts\main.lua), enabling via enabled.txt/mods.txt, shared libraries, hot reload.
- Baseline in `skills/refs/astroneer-modding/`, live `SKILL.md` squashed from it.

### Changed
- Skill scope narrowed from .pak/content mods plus UE4SS to loose UE4SS Lua mods only; upstream `astroneermodding` repo dump no longer required.

### Removed
- `.pak`-based content-mod workflow, ModdingKit/UE code-blueprint section, `metadata.json` and pak naming rules.
