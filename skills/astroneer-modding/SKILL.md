---
name: astroneer-modding
description: >
  Reference for Astroneer UE4SS Lua mods: /Script/Astro. classes and functions for
  hook targets (NotifyOnNewObject, RegisterHook, StaticFindObject, FindObject, UEHelpers).
metadata:
  version: "0.3.0"
---

# Astroneer Modding (loose UE4SS Lua mods)

Reference for writing Astroneer UE4SS Lua mods installed as loose folders under
`ue4ss\Mods\<ModName>\Scripts\main.lua`.

Contents come from a `Ctrl+J` UE4SS object dump of Astroneer (668 `/Script/Astro.`
classes). The raw dump is not committed — gitignored due to size. Each class has its
own folder under `references/` with an `index.md` listing its full function set.

## Items

- `references/PhysicalItem.md` — PhysicalItem (61 funcs).
- `references/ItemComponent.md` — ItemComponent (32 funcs).
- `references/ItemStatics.md` — ItemStatics (40 funcs).
- `references/JetpackItem.md` — JetpackItem (35 funcs).
- `references/SnailItem.md` — SnailItem (30 funcs).
- `references/VtolItem.md` — VtolItem (31 funcs).
- `references/HoverboardItem.md` — HoverboardItem (15 funcs).
- `references/ItemPad.md` — ItemPad (12 funcs).
- `references/ItemType.md` — ItemType (3 funcs).
- `references/ActorItemConverterComponent.md` — ActorItemConverterComponent (20 funcs).
- `references/DeployableItemPackageComponent.md` — DeployableItemPackageComponent (18 funcs).

## Slots

- `references/SlotsComponent.md` — SlotsComponent (72 funcs).
- `references/SlotStatics.md` — SlotStatics (99 funcs).
- `references/SlotConnection.md` — SlotConnection (28 funcs).
- `references/ItemSlot.md` — ItemSlot (6 funcs).
- `references/PowerSlot.md` — PowerSlot (6 funcs).
- `references/SlotOrganizationRule.md` — SlotOrganizationRule (4 funcs).

## Power and oxygen

- `references/PowerComponent.md` — PowerComponent (23 funcs).
- `references/OxygenatorComponent.md` — OxygenatorComponent (8 funcs).
- `references/StreamingPowerSplitter.md` — StreamingPowerSplitter (6 funcs).
- `references/StreamingPowerSystem.md` — StreamingPowerSystem (4 funcs).
- `references/ActorStreamingPowerCableComponent.md` — ActorStreamingPowerCableComponent (5 funcs).
- `references/ActorStreamingPowerNodeComponent.md` — ActorStreamingPowerNodeComponent (1 func).
- `references/LargeBattery.md` — LargeBattery (3 funcs).
- `references/MediumBattery.md` — MediumBattery (2 funcs).
- `references/BatteryActuator.md` — BatteryActuator (6 funcs).
- `references/ActorSolarPowerGeneratorComponent.md` — ActorSolarPowerGeneratorComponent (7 funcs).
- `references/ActorWindPowerGeneratorComponent.md` — ActorWindPowerGeneratorComponent (1 func).

## Terrain

- `references/TerrainAnalyzerComponent.md` — TerrainAnalyzerComponent (12 funcs).
- `references/TerrainBrush.md` — TerrainBrush (8 funcs).
- `references/TerrainPhysicsComponent.md` — TerrainPhysicsComponent (10 funcs).

## Tools

- `references/DeformTool.md` — DeformTool (70 funcs).
- `references/MultiTool.md` — MultiTool (67 funcs).
- `references/PlayerToolComponent.md` — PlayerToolComponent (4 funcs).

## Vehicles and shuttles

- `references/VehicleBase.md` — VehicleBase (7 funcs).
- `references/VehicleDrill.md` — VehicleDrill (29 funcs).
- `references/RailCarBase.md` — RailCarBase (29 funcs).
- `references/RailPostComponent.md` — RailPostComponent (20 funcs).
- `references/RailPostStationComponent.md` — RailPostStationComponent (10 funcs).
- `references/Shuttle.md` — Shuttle (3 funcs).
- `references/ShuttleAutomationComponent.md` — ShuttleAutomationComponent (17 funcs).

## Backpack and printers

- `references/Backpack.md` — Backpack (33 funcs).
- `references/PrinterComponent.md` — PrinterComponent (61 funcs).
- `references/MegastructurePrinterLogicComponent.md` — MegastructurePrinterLogicComponent (17 funcs).
- `references/BreadboardPrinterComponent.md` — BreadboardPrinterComponent (22 funcs).
- `references/MegaPrinterDrone.md` — MegaPrinterDrone (12 funcs).

## Research

- `references/ResearchSystem.md` — ResearchSystem (15 funcs).
- `references/ActorResearchComponent.md` — ActorResearchComponent (4 funcs).

## Planets

- `references/PlanetStatics.md` — PlanetStatics (35 funcs).
- `references/AstroPlanet.md` — AstroPlanet (20 funcs).
- `references/MiniPlanet.md` — MiniPlanet (3 funcs).

## Tether

- `references/TetherAttachComponent.md` — TetherAttachComponent (12 funcs).
- `references/TetherBooper.md` — TetherBooper (8 funcs).
- `references/TetherNetwork.md` — TetherNetwork (4 funcs).
- `references/TetherPostComponent.md` — TetherPostComponent (4 funcs).

## Player and UI

- `references/PlayController.md` — PlayController (194 funcs).
- `references/AstroCharacter.md` — AstroCharacter (83 funcs).
- `references/AstroCharacterMovementComponent.md` — AstroCharacterMovementComponent (21 funcs).
- `references/AstroCheatManager.md` — AstroCheatManager (70 funcs).
