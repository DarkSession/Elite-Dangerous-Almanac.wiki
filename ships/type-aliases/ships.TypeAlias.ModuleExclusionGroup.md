[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ModuleExclusionGroup

# Type Alias: ModuleExclusionGroup

> **ModuleExclusionGroup** = `"cargoScanner"` \| `"detailedSurfaceScanner"` \| `"discoveryScanner"` \| `"dockingComputer"` \| `"experimentalModuleStabiliser"` \| `"experimentalUtility"` \| `"fighterHangar"` \| `"frameShiftDriveInterdictor"` \| `"frameShiftWakeScanner"` \| `"fuelScoop"` \| `"guardianFsdBooster"` \| `"killWarrantScanner"` \| `"multiLimpetController"` \| `"pulseWaveAnalyser"` \| `"refinery"` \| `"shieldGenerator"` \| `"supercruiseAssist"`

Defined in: [src/ships/modules.ts:99](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/ships/modules.ts#L99)

A game-enforced one-per-ship family. Two modules with the same value cannot be
fitted to one hull at the same time, even when they occupy different slots.
