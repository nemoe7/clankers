# Astroneer Modding Skill

## 2026-12-27

### Added
- New skill `astroneer-modding`: baseline in `skills/refs/astroneer-modding/`, live `SKILL.md` squashed from it.
- Content-mod workflow (repak, UAssetGUI, Modloader) and Lua mods via UE4SS (`enable_ue4ss`, `UE4SS\Scripts\main.lua` in the pak), with `metadata.json` schema v2 and `{PRIORITY}-{MOD ID}-{VERSION}_P.pak` naming rules.
- Upstream source `gh/AstroTechies/astroneermodding`: pull it into `skills/astroneer-modding/` yourself. It is gitignored and not vendored.
