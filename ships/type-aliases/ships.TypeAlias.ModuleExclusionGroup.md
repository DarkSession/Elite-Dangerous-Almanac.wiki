[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ModuleExclusionGroup

# Type Alias: ModuleExclusionGroup

> **ModuleExclusionGroup** = `"cargoScanner"` \| `"detailedSurfaceScanner"` \| `"discoveryScanner"` \| `"dockingComputer"` \| `"experimentalModuleStabiliser"` \| `"experimentalUtility"` \| `"fighterHangar"` \| `"frameShiftDriveInterdictor"` \| `"frameShiftWakeScanner"` \| `"fuelScoop"` \| `"guardianFsdBooster"` \| `"killWarrantScanner"` \| `"multiLimpetController"` \| `"pulseWaveAnalyser"` \| `"refinery"` \| `"shieldGenerator"` \| `"supercruiseAssist"`

Defined in: [src/ships/modules.ts:106](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/ships/modules.ts#L106)

A game-enforced one-per-ship family. Two modules with the same value cannot be
fitted to one hull at the same time, even when they occupy different slots.
