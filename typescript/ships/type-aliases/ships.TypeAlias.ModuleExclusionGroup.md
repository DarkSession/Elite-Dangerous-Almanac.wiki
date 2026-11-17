[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ModuleExclusionGroup

# Type Alias: ModuleExclusionGroup

> **ModuleExclusionGroup** = `"cargoScanner"` \| `"detailedSurfaceScanner"` \| `"discoveryScanner"` \| `"dockingComputer"` \| `"experimentalModuleStabiliser"` \| `"experimentalUtility"` \| `"fighterHangar"` \| `"frameShiftDriveInterdictor"` \| `"frameShiftWakeScanner"` \| `"fuelScoop"` \| `"guardianFsdBooster"` \| `"killWarrantScanner"` \| `"multiLimpetController"` \| `"pulseWaveAnalyser"` \| `"refinery"` \| `"shieldGenerator"` \| `"supercruiseAssist"`

Defined in: [src/ships/modules.ts:106](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/modules.ts#L106)

A game-enforced one-per-ship family. Two modules with the same value cannot be
fitted to one hull at the same time, even when they occupy different slots.
