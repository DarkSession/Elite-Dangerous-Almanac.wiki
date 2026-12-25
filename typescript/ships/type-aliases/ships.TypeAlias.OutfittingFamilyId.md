[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / OutfittingFamilyId

# Type Alias: OutfittingFamilyId

> **OutfittingFamilyId** = `"armour"` \| `"powerPlants"` \| `"engines"` \| `"fsd"` \| `"lifeSupport"` \| `"powerDistributors"` \| `"sensors"` \| `"fuelTanks"` \| `"dockingComputers"` \| `"shieldGenerators"` \| `"shieldCellBanks"` \| `"cargoRacks"` \| `"hatchBreakerLimpets"` \| `"surfaceScanners"` \| `"fuelScoops"` \| `"refineries"` \| `"fsdInterdictors"` \| `"afms"` \| `"hullReinforcements"` \| `"collectorLimpets"` \| `"fuelTransferLimpets"` \| `"prospectingLimpets"` \| `"planetaryVehicleHangars"` \| `"planetaryApproachSuites"` \| `"cargoHatches"` \| `"passengerCabins"` \| `"vesselHangars"` \| `"moduleReinforcements"` \| `"repairLimpets"` \| `"researchLimpets"` \| `"decontaminationLimpets"` \| `"guardianShieldReinforcementPackages"` \| `"fsdBoosters"` \| `"guardianHybridPowerDistributors"` \| `"guardianHybridPowerPlants"` \| `"reconLimpets"` \| `"flightAssists"` \| `"miningMultiLimpetControllers"` \| `"multiLimpetControllers"` \| `"experimentalWeaponStabilisers"` \| `"emissionsSinkStabilisers"` \| `"pulseLasers"` \| `"burstLasers"` \| `"beamLasers"` \| `"cannons"` \| `"fragmentCannons"` \| `"multiCannons"` \| `"plasmaAccelerators"` \| `"railGuns"` \| `"missiles"` \| `"mines"` \| `"torpedoes"` \| `"miningLasers"` \| `"remoteReleaseFlakLaunchers"` \| `"axMissileRacks"` \| `"axMultiCannons"` \| `"guardianGaussCannons"` \| `"remoteReleaseFlechetteLaunchers"` \| `"guardianPlasmaChargers"` \| `"guardianShardCannons"` \| `"shockCannons"` \| `"subSurfaceDisplacementMissiles"` \| `"abrasionBlasters"` \| `"miningTools"` \| `"subSurfaceExtractionMissiles"` \| `"guardianNaniteTorpedoPylons"` \| `"chaffLaunchers"` \| `"ecms"` \| `"heatsinkLaunchers"` \| `"pointDefence"` \| `"manifestScanners"` \| `"wakeScanners"` \| `"killWarrantScanners"` \| `"manifestScanNeutralisers"` \| `"scannerScramblers"` \| `"shieldBoosters"` \| `"shutdownFieldNeutralisers"` \| `"xenoScanners"` \| `"pulseWaveAnalyser"` \| `"causticSinkLaunchers"`

Defined in: [src/ships/module-families.ts:33](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/module-families.ts#L33)

A stable identifier for an outfitting module family.

## Remarks

These are the keys of [OUTFITTING\_FAMILIES](../wiki/ships.Variable.OUTFITTING_FAMILIES). Every module carries one, core
modules included, so an outfitting list can group every choice
`ShipLoadout.modulesForSlot()` returns without a private taxonomy. Closely related
variants share a family: Mk II and corrosion-resistant racks are `cargoRacks`, and a
pre-engineered or Powerplay variant stays in its base module's family.

## Example

```ts
import type { OutfittingFamilyId } from '@elite-dangerous-almanac/core/ships/module-families';

const family: OutfittingFamilyId = 'shieldGenerators';
```
