[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ModuleExclusionGroup

# Type Alias: ModuleExclusionGroup

> **ModuleExclusionGroup** = `"cargoScanner"` \| `"detailedSurfaceScanner"` \| `"discoveryScanner"` \| `"dockingComputer"` \| `"experimentalModuleStabiliser"` \| `"experimentalUtility"` \| `"fighterHangar"` \| `"frameShiftDriveInterdictor"` \| `"frameShiftWakeScanner"` \| `"fuelScoop"` \| `"guardianFsdBooster"` \| `"killWarrantScanner"` \| `"multiLimpetController"` \| `"pulseWaveAnalyser"` \| `"refinery"` \| `"shieldGenerator"` \| `"supercruiseAssist"`

Defined in: [src/ships/modules.ts:106](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/modules.ts#L106)

A game-enforced one-per-ship family. Two modules with the same value cannot be
fitted to one hull at the same time, even when they occupy different slots.
