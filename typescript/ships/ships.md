[@elite-dangerous-almanac/core](../wiki/modules) / ships

# ships

Ship and outfitting data for Elite Dangerous — Frontier's shipyard and outfitting
registries.

This entry point re-exports the ships feature area. Every symbol is also reachable
from its own module, so bundlers can drop anything you do not use.

**Working with a whole build? Start with [ShipLoadout](../wiki/ships.Class.ShipLoadout)** — it reads a SLEF
export ([ShipLoadout.fromSlef](../wiki/ships.Class.ShipLoadout#fromslef)) or a journal `Loadout` event
([ShipLoadout.fromLoadout](../wiki/ships.Class.ShipLoadout#fromloadout)), writes either back out
([ShipLoadout.toSlefString](../wiki/ships.Class.ShipLoadout#toslefstring), [ShipLoadout.toLoadoutEvent](../wiki/ships.Class.ShipLoadout#toloadoutevent)), fits modules
and applies engineering, and carries the figures a capture stated (`unladenMass`,
`rebuy`) — keeping what a capture said it *paid* apart from what the build is worth at
retail ([ShipLoadout.sourcePurchase](../wiki/ships.Class.ShipLoadout#sourcepurchase)). **[BuildMetrics](../wiki/ships.Class.BuildMetrics) is the other
half**: `BuildMetrics.of(build)` answers the questions apps actually ask
([BuildMetrics.maxJumpRange](../wiki/ships.Class.BuildMetrics#maxjumprange), [BuildMetrics.powerBudget](../wiki/ships.Class.BuildMetrics#powerbudget),
[BuildMetrics.shieldMetricsResult](../wiki/ships.Class.BuildMetrics#shieldmetricsresult)), so an editor need not import the calculations nor
a viewer the editors. Together they are the batteries-included facade and pull in
every catalogue; everything below is what they are built from, so drop to the pieces
when you need one answer rather than a whole ship.

The area has five layers:

- **Ships** — [SHIPS](../wiki/ships.Variable.SHIPS) and the [getShipBySymbol](../wiki/ships.Function.getShipBySymbol) / [getShipByName](../wiki/ships.Function.getShipByName)
  lookups; each [Ship](../wiki/ships.Interface.Ship) carries the hull's identity, stats and slot layout
  together. [SHIP\_GUNSIGHTS](../wiki/ships.Variable.SHIP_GUNSIGHTS) and [projectGunsight](../wiki/ships.Function.projectGunsight) place a hull's fixed
  mounts at any target range, and the
  [default-loadouts](../wiki/ships.default-loadouts.Variable.DEFAULT_LOADOUTS) subpath carries
  the stock modules [ShipLoadout.default](../wiki/ships.Class.ShipLoadout#default) turns into a live build.
- **Modules** — the [OutfittingModule](../wiki/ships.Interface.OutfittingModule) type and the lookups
  ([getModuleBySymbol](../wiki/ships.Function.getModuleBySymbol) & co.), which search the whole catalogue unless you hand
  them a narrower set; capability guards such as [hasWeaponDamageStats](../wiki/ships.Function.hasWeaponDamageStats) narrow
  the sparse record before stat access. The catalogues live on explicit subpaths split
  by Frontier's four outfitting categories —
  [CORE\_MODULES](../wiki/ships.modules-core.Variable.CORE_MODULES),
  [INTERNAL\_MODULES](../wiki/ships.modules-internal.Variable.INTERNAL_MODULES),
  [HARDPOINT\_MODULES](../wiki/ships.modules-hardpoint.Variable.HARDPOINT_MODULES),
  [UTILITY\_MODULES](../wiki/ships.modules-utility.Variable.UTILITY_MODULES) and
  [ALL\_MODULES](../wiki/ships.modules-all.Variable.ALL_MODULES) — so importing one never bundles
  the rest.
- **Jump range & SLEF** — [frameShiftDriveMassFactor](../wiki/ships.Function.frameShiftDriveMassFactor),
  [singleJumpRange](../wiki/ships.Function.singleJumpRange), [fuelPerJump](../wiki/ships.Function.fuelPerJump) and [totalRange](../wiki/ships.Function.totalRange) are pure maths
  over [FrameShiftDriveParams](../wiki/ships.Interface.FrameShiftDriveParams); [parseSlef](../wiki/ships.Function.parseSlef) reads an Inara SLEF export — or
  a bare journal `Loadout` event — and [toSlef](../wiki/ships.Function.toSlef) / [stringifySlef](../wiki/ships.Function.stringifySlef) write one
  back out.
- **Build metrics** — the rest of what an outfitting screen shows, each its own
  data-free module: [powerBudget](../wiki/ships.Function.powerBudget), [shieldMetrics](../wiki/ships.Function.shieldMetrics) and
  [armourMetrics](../wiki/ships.Function.armourMetrics) (with [stackShieldResistance](../wiki/ships.Function.stackShieldResistance) /
  [stackArmourResistance](../wiki/ships.Function.stackArmourResistance) behind their resistances), [weaponMetrics](../wiki/ships.Function.weaponMetrics),
  [mobilityMetrics](../wiki/ships.Function.mobilityMetrics), [shieldRecovery](../wiki/ships.Function.shieldRecovery), [distributorMetrics](../wiki/ships.Function.distributorMetrics),
  [ammunitionCapacity](../wiki/ships.Function.ammunitionCapacity) and [heatMetrics](../wiki/ships.Function.heatMetrics). A pip allocation is always a
  separate call over the bare figure, one entry point per capacitor:
  [shieldCapacitorMetrics](../wiki/ships.Function.shieldCapacitorMetrics) for SYS, [mobilityCapacitorMetrics](../wiki/ships.Function.mobilityCapacitorMetrics) for ENG
  and [weaponsCapacitorMetrics](../wiki/ships.Function.weaponsCapacitorMetrics) for WEP.
- **Engineering** — [computeModifiers](../wiki/ships.Function.computeModifiers) applies the primitive legs of a
  [BLUEPRINTS](../wiki/ships.Variable.BLUEPRINTS) recipe and an [EXPERIMENTAL\_EFFECTS](../wiki/ships.Variable.EXPERIMENTAL_EFFECTS) entry;
  [ShipLoadout.applyBlueprint](../wiki/ships.Class.ShipLoadout#applyblueprint) presents that result under Frontier's journal
  labels, while [ShipLoadout.setPreEngineeredVariant](../wiki/ships.Class.ShipLoadout#setpreengineeredvariant) fits a fixed article that
  arrives engineered. [ENGINEERING\_OPTION\_GROUPS](../wiki/ships.Variable.ENGINEERING_OPTION_GROUPS) answers what a module *can*
  take, and [PRE\_ENGINEERED\_MODULES](../wiki/ships.Variable.PRE_ENGINEERED_MODULES) covers the articles you cannot craft.
  Material shopping data lives on the
  [blueprint-costs](../wiki/ships.blueprint-costs.Variable.BLUEPRINT_COSTS) and
  [experimental-effect-costs](../wiki/ships.experimental-effect-costs.Variable.EXPERIMENTAL_EFFECT_COSTS)
  subpaths, so a consumer can price one recipe without the mechanics — and the facade
  carries them, since [BuildMetrics.buildCost](../wiki/ships.Class.BuildMetrics#buildcost) prices a whole build. A blueprint
  cost carries both halves of what a climb takes: the materials and the Merc Coin 25 of
  the recipes charge beside them.

The registries use two distinct Frontier identity spaces. `symbol` identifies an
item — a hull, module, material, micro-resource or commodity — and is what item and
journal `Item` lookups accept. Engineering catalogues carry ids of their own:
`blueprintSymbol` names a recipe, a fixed variant's identity included, and
`experimentalEffectSymbol` names an effect. Those two are what the journal writes in
`Engineering.BlueprintName` and `Engineering.ExperimentalEffect` respectively; the few
colliding blueprint aliases are resolved for their module by
[resolveBlueprintForModule](../wiki/ships.Function.resolveBlueprintForModule).
Pre-engineered variants are found from the base module's `symbol` with
[getPreEngineeredVariants](../wiki/ships.Function.getPreEngineeredVariants).

Entity catalogues ([SHIPS](../wiki/ships.Variable.SHIPS), the module catalogues, [PRE\_ENGINEERED\_MODULES](../wiki/ships.Variable.PRE_ENGINEERED_MODULES))
are readonly arrays whose values carry their own identity; engineering catalogues
([BLUEPRINTS](../wiki/ships.Variable.BLUEPRINTS), [EXPERIMENTAL\_EFFECTS](../wiki/ships.Variable.EXPERIMENTAL_EFFECTS), [ENGINEERING\_OPTION\_GROUPS](../wiki/ships.Variable.ENGINEERING_OPTION_GROUPS))
are keyed by that identity instead — enumerate them with `Object.values()`. Prefer the
case-insensitive lookups ([getBlueprint](../wiki/ships.Function.getBlueprint), [getExperimentalEffect](../wiki/ships.Function.getExperimentalEffect),
[getBlueprintCosts](../wiki/ships.blueprint-costs.Function.getBlueprintCosts),
[getExperimentalEffectCost](../wiki/ships.experimental-effect-costs.Function.getExperimentalEffectCost))
to indexing a map with caller- or journal-supplied text.

Identity primarily from EDCD FDevIDs (`shipyard.csv`, `outfitting.csv`), with
supplemental module identities documented in the source record; stats and slot
layouts from EDCD/coriolis-data and EDSY. See [`data/ships/SOURCES.md`](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/main/data/ships/SOURCES.md).

## Examples

**The whole-build layer.** [ShipLoadout](../wiki/ships.Class.ShipLoadout) reads a capture and answers the
questions an outfitting screen asks. This is the one to start from, and the one that
pulls in every catalogue.

```ts
import { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';
import { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';
import type { LoadoutEvent } from '@elite-dangerous-almanac/core/ships/slef';

declare const event: LoadoutEvent;

// Figures below are one build's — a Krait Phantom explorer.
const metrics = BuildMetrics.of(ShipLoadout.fromLoadout(event));
metrics.maxJumpRange(); // -> 60.5478  (ly)
metrics.powerBudget().withinBudget; // -> true
metrics.shieldMetricsResult().value?.strength; // -> 743.12   (MJ)
metrics.weaponMetrics().total.damagePerSecond; // -> 34
```

**The lookup layer.** One small hull catalogue, and the outfitting modules split by
Frontier's four categories. Lookups ignore case and surrounding whitespace.

```ts
import { getShipBySymbol } from '@elite-dangerous-almanac/core/ships/ships';
import { getModuleBySymbol } from '@elite-dangerous-almanac/core/ships/modules';
import { CORE_MODULES } from '@elite-dangerous-almanac/core/ships/modules-core';

getShipBySymbol('empire_trader')?.name; // -> 'Imperial Clipper'

// Pass a category to bound what you bundle; omit it to search every module.
getModuleBySymbol('Int_Hyperdrive_Size6_Class5', CORE_MODULES)?.name;
// -> 'Frame Shift Drive'
```

**The data-free layer.** Each calculation is its own module over plain constants, so
it costs nothing but the function — no catalogue, no build. `./power`, `./shields`,
`./shield-capacitor`, `./armour`, `./weapons`, `./weapons-capacitor`, `./mobility`,
`./mobility-capacitor`, `./ammunition` and `./resistances` are the same shape.

```ts
import { singleJumpRange } from '@elite-dangerous-almanac/core/ships/jump-range';

singleJumpRange(1237.3, 6.8, {
    optMass: 7528.04,
    maxFuel: 6.8,
    fuelMul: 0.011,
    fuelPower: 2.5025,
    jumpBoost: 10.5, // Guardian FSD Booster
}); // -> 89.4147  (ly)
```

## Classes

- [BuildMetrics](../wiki/ships.Class.BuildMetrics)
- [LoadoutEditError](../wiki/ships.Class.LoadoutEditError)
- [ShipLoadout](../wiki/ships.Class.ShipLoadout)

## Interfaces

- [AmmunitionCapacity](../wiki/ships.Interface.AmmunitionCapacity)
- [AmmunitionStats](../wiki/ships.Interface.AmmunitionStats)
- [ApplyBlueprintOptions](../wiki/ships.Interface.ApplyBlueprintOptions)
- [ArmourInput](../wiki/ships.Interface.ArmourInput)
- [ArmourMetrics](../wiki/ships.Interface.ArmourMetrics)
- [AvailableBlueprint](../wiki/ships.Interface.AvailableBlueprint)
- [Blueprint](../wiki/ships.Interface.Blueprint)
- [BlueprintFeature](../wiki/ships.Interface.BlueprintFeature)
- [BlueprintGrade](../wiki/ships.Interface.BlueprintGrade)
- [BlueprintModuleEngineering](../wiki/ships.Interface.BlueprintModuleEngineering)
- [BuildCost](../wiki/ships.Interface.BuildCost)
- [BuildCredits](../wiki/ships.Interface.BuildCredits)
- [BuildMass](../wiki/ships.Interface.BuildMass)
- [BuildSlotBase](../wiki/ships.Interface.BuildSlotBase)
- [BuildWeaponMetrics](../wiki/ships.Interface.BuildWeaponMetrics)
- [BulkheadParams](../wiki/ships.Interface.BulkheadParams)
- [CalculationIssue](../wiki/ships.Interface.CalculationIssue)
- [CellBankInput](../wiki/ships.Interface.CellBankInput)
- [CellBankMetrics](../wiki/ships.Interface.CellBankMetrics)
- [CellBankSummary](../wiki/ships.Interface.CellBankSummary)
- [CoreBuildSlot](../wiki/ships.Interface.CoreBuildSlot)
- [CoreSlots](../wiki/ships.Interface.CoreSlots)
- [DamageComponents](../wiki/ships.Interface.DamageComponents)
- [DamageDistribution](../wiki/ships.Interface.DamageDistribution)
- [DamageResistanceParams](../wiki/ships.Interface.DamageResistanceParams)
- [DamageSplit](../wiki/ships.Interface.DamageSplit)
- [DamageTypeValues](../wiki/ships.Interface.DamageTypeValues)
- [DistributorCapacitorMetrics](../wiki/ships.Interface.DistributorCapacitorMetrics)
- [DistributorInput](../wiki/ships.Interface.DistributorInput)
- [DistributorMetrics](../wiki/ships.Interface.DistributorMetrics)
- [DistributorOptions](../wiki/ships.Interface.DistributorOptions)
- [DistributorPips](../wiki/ships.Interface.DistributorPips)
- [EngineeringMaterial](../wiki/ships.Interface.EngineeringMaterial)
- [EngineeringModifier](../wiki/ships.Interface.EngineeringModifier)
- [EngineeringNormalizationUnchanged](../wiki/ships.Interface.EngineeringNormalizationUnchanged)
- [EngineeringNormalizationUnsupported](../wiki/ships.Interface.EngineeringNormalizationUnsupported)
- [EngineeringNormalized](../wiki/ships.Interface.EngineeringNormalized)
- [EngineeringOptionGroup](../wiki/ships.Interface.EngineeringOptionGroup)
- [ExperimentalContribution](../wiki/ships.Interface.ExperimentalContribution)
- [ExperimentalEffect](../wiki/ships.Interface.ExperimentalEffect)
- [ExperimentalEffectUnchanged](../wiki/ships.Interface.ExperimentalEffectUnchanged)
- [ExperimentalEffectUnsupported](../wiki/ships.Interface.ExperimentalEffectUnsupported)
- [ExperimentalEffectUpdated](../wiki/ships.Interface.ExperimentalEffectUpdated)
- [FittedModule](../wiki/ships.Interface.FittedModule)
- [FittedWeaponMetrics](../wiki/ships.Interface.FittedWeaponMetrics)
- [FrameShiftDriveJumpStats](../wiki/ships.Interface.FrameShiftDriveJumpStats)
- [FrameShiftDriveParams](../wiki/ships.Interface.FrameShiftDriveParams)
- [FuelCapacity](../wiki/ships.Interface.FuelCapacity)
- [GunsightPoint](../wiki/ships.Interface.GunsightPoint)
- [HardpointBuildSlot](../wiki/ships.Interface.HardpointBuildSlot)
- [HardpointSlotSpec](../wiki/ships.Interface.HardpointSlotSpec)
- [HeatInput](../wiki/ships.Interface.HeatInput)
- [HeatMetrics](../wiki/ships.Interface.HeatMetrics)
- [HeatState](../wiki/ships.Interface.HeatState)
- [HeatWeapon](../wiki/ships.Interface.HeatWeapon)
- [HullReinforcementParams](../wiki/ships.Interface.HullReinforcementParams)
- [JumpOptions](../wiki/ships.Interface.JumpOptions)
- [JumpRangeSummary](../wiki/ships.Interface.JumpRangeSummary)
- [LoadoutCalculationModule](../wiki/ships.Interface.LoadoutCalculationModule)
- [LoadoutEvent](../wiki/ships.Interface.LoadoutEvent)
- [LoadoutExportOptions](../wiki/ships.Interface.LoadoutExportOptions)
- [LoadoutIssue](../wiki/ships.Interface.LoadoutIssue)
- [LoadoutMass](../wiki/ships.Interface.LoadoutMass)
- [LoadoutModule](../wiki/ships.Interface.LoadoutModule)
- [LoadoutValidation](../wiki/ships.Interface.LoadoutValidation)
- [LoadoutValidationInput](../wiki/ships.Interface.LoadoutValidationInput)
- [MassCurveStats](../wiki/ships.Interface.MassCurveStats)
- [MobilityCapacitorInput](../wiki/ships.Interface.MobilityCapacitorInput)
- [MobilityCapacitorMetrics](../wiki/ships.Interface.MobilityCapacitorMetrics)
- [MobilityCapacitorOptions](../wiki/ships.Interface.MobilityCapacitorOptions)
- [MobilityInput](../wiki/ships.Interface.MobilityInput)
- [MobilityMetrics](../wiki/ships.Interface.MobilityMetrics)
- [ModuleLimitEntry](../wiki/ships.Interface.ModuleLimitEntry)
- [ModuleLimitIncrease](../wiki/ships.Interface.ModuleLimitIncrease)
- [ModuleLimitUsage](../wiki/ships.Interface.ModuleLimitUsage)
- [ModuleReinforcementParams](../wiki/ships.Interface.ModuleReinforcementParams)
- [OptionalBuildSlot](../wiki/ships.Interface.OptionalBuildSlot)
- [OptionalSlotSpec](../wiki/ships.Interface.OptionalSlotSpec)
- [OutfittingModule](../wiki/ships.Interface.OutfittingModule)
- [OutfittingModuleIdentity](../wiki/ships.Interface.OutfittingModuleIdentity)
- [OutfittingModuleStats](../wiki/ships.Interface.OutfittingModuleStats)
- [ParsedSlot](../wiki/ships.Interface.ParsedSlot)
- [PowerBand](../wiki/ships.Interface.PowerBand)
- [PowerBudget](../wiki/ships.Interface.PowerBudget)
- [PowerConsumer](../wiki/ships.Interface.PowerConsumer)
- [PowerConsumerResult](../wiki/ships.Interface.PowerConsumerResult)
- [PowerDistributorStats](../wiki/ships.Interface.PowerDistributorStats)
- [PowerGenerationStats](../wiki/ships.Interface.PowerGenerationStats)
- [PreEngineeredModifier](../wiki/ships.Interface.PreEngineeredModifier)
- [PreEngineeredVariant](../wiki/ships.Interface.PreEngineeredVariant)
- [ProjectileRangeBoundaries](../wiki/ships.Interface.ProjectileRangeBoundaries)
- [ShieldBoosterParams](../wiki/ships.Interface.ShieldBoosterParams)
- [ShieldCapacitorInput](../wiki/ships.Interface.ShieldCapacitorInput)
- [ShieldCapacitorMetrics](../wiki/ships.Interface.ShieldCapacitorMetrics)
- [ShieldCapacitorOptions](../wiki/ships.Interface.ShieldCapacitorOptions)
- [ShieldGeneratorParams](../wiki/ships.Interface.ShieldGeneratorParams)
- [ShieldInput](../wiki/ships.Interface.ShieldInput)
- [ShieldMetrics](../wiki/ships.Interface.ShieldMetrics)
- [ShieldRecovery](../wiki/ships.Interface.ShieldRecovery)
- [ShieldRecoveryInput](../wiki/ships.Interface.ShieldRecoveryInput)
- [ShieldRecoveryOptions](../wiki/ships.Interface.ShieldRecoveryOptions)
- [ShieldRegenerationStats](../wiki/ships.Interface.ShieldRegenerationStats)
- [Ship](../wiki/ships.Interface.Ship)
- [ShipSlots](../wiki/ships.Interface.ShipSlots)
- [SimpleBuildSlot](../wiki/ships.Interface.SimpleBuildSlot)
- [SlefDiagnostic](../wiki/ships.Interface.SlefDiagnostic)
- [SlefEntry](../wiki/ships.Interface.SlefEntry)
- [SlefExportOptions](../wiki/ships.Interface.SlefExportOptions)
- [SlefHeader](../wiki/ships.Interface.SlefHeader)
- [SlefInspection](../wiki/ships.Interface.SlefInspection)
- [SlefStringifyOptions](../wiki/ships.Interface.SlefStringifyOptions)
- [SourceModuleValue](../wiki/ships.Interface.SourceModuleValue)
- [SourcePurchaseRecord](../wiki/ships.Interface.SourcePurchaseRecord)
- [StandardLoadInputs](../wiki/ships.Interface.StandardLoadInputs)
- [ThrusterCurveParams](../wiki/ships.Interface.ThrusterCurveParams)
- [ThrusterParams](../wiki/ships.Interface.ThrusterParams)
- [TotalRangeDetails](../wiki/ships.Interface.TotalRangeDetails)
- [ValidationModule](../wiki/ships.Interface.ValidationModule)
- [WeaponDamageStats](../wiki/ships.Interface.WeaponDamageStats)
- [WeaponMetrics](../wiki/ships.Interface.WeaponMetrics)
- [WeaponsCapacitorInput](../wiki/ships.Interface.WeaponsCapacitorInput)
- [WeaponsCapacitorMetrics](../wiki/ships.Interface.WeaponsCapacitorMetrics)
- [WeaponsOptions](../wiki/ships.Interface.WeaponsOptions)
- [WeaponStats](../wiki/ships.Interface.WeaponStats)
- [WeaponTotals](../wiki/ships.Interface.WeaponTotals)

## Type Aliases

- [BlueprintGrades](../wiki/ships.TypeAlias.BlueprintGrades)
- [BuildSlot](../wiki/ships.TypeAlias.BuildSlot)
- [CalculationIssueReason](../wiki/ships.TypeAlias.CalculationIssueReason)
- [CalculationResult](../wiki/ships.TypeAlias.CalculationResult)
- [CoreSlotType](../wiki/ships.TypeAlias.CoreSlotType)
- [DamageResistances](../wiki/ships.TypeAlias.DamageResistances)
- [DamageType](../wiki/ships.TypeAlias.DamageType)
- [EngineeringGroupId](../wiki/ships.TypeAlias.EngineeringGroupId)
- [EngineeringNormalizationCode](../wiki/ships.TypeAlias.EngineeringNormalizationCode)
- [EngineeringNormalizationResult](../wiki/ships.TypeAlias.EngineeringNormalizationResult)
- [ExperimentalEffectMutationCode](../wiki/ships.TypeAlias.ExperimentalEffectMutationCode)
- [ExperimentalEffectMutationResult](../wiki/ships.TypeAlias.ExperimentalEffectMutationResult)
- [FixedMountRepairResult](../wiki/ships.TypeAlias.FixedMountRepairResult)
- [GunsightOffset](../wiki/ships.TypeAlias.GunsightOffset)
- [HardpointRestriction](../wiki/ships.TypeAlias.HardpointRestriction)
- [ImmovableReason](../wiki/ships.TypeAlias.ImmovableReason)
- [LoadoutEditErrorCode](../wiki/ships.TypeAlias.LoadoutEditErrorCode)
- [LoadoutImportOutcome](../wiki/ships.TypeAlias.LoadoutImportOutcome)
- [LoadoutIssueCode](../wiki/ships.TypeAlias.LoadoutIssueCode)
- [LoadoutIssueParam](../wiki/ships.TypeAlias.LoadoutIssueParam)
- [LoadoutIssueParams](../wiki/ships.TypeAlias.LoadoutIssueParams)
- [LoadoutSlot](../wiki/ships.TypeAlias.LoadoutSlot)
- [ModifierMethod](../wiki/ships.TypeAlias.ModifierMethod)
- [ModuleCategory](../wiki/ships.TypeAlias.ModuleCategory)
- [ModuleEngineering](../wiki/ships.TypeAlias.ModuleEngineering)
- [ModuleExclusionGroup](../wiki/ships.TypeAlias.ModuleExclusionGroup)
- [ModuleFitConstraint](../wiki/ships.TypeAlias.ModuleFitConstraint)
- [ModuleGuidance](../wiki/ships.TypeAlias.ModuleGuidance)
- [ModuleLimitGroup](../wiki/ships.TypeAlias.ModuleLimitGroup)
- [ModuleMount](../wiki/ships.TypeAlias.ModuleMount)
- [ModuleRating](../wiki/ships.TypeAlias.ModuleRating)
- [ModuleSlot](../wiki/ships.TypeAlias.ModuleSlot)
- [OptionalRestriction](../wiki/ships.TypeAlias.OptionalRestriction)
- [OutfittingFamilyId](../wiki/ships.TypeAlias.OutfittingFamilyId)
- [PreEngineeredAcquisition](../wiki/ships.TypeAlias.PreEngineeredAcquisition)
- [ShipGunsight](../wiki/ships.TypeAlias.ShipGunsight)
- [ShipGunsightCatalogue](../wiki/ships.TypeAlias.ShipGunsightCatalogue)
- [Slef](../wiki/ships.TypeAlias.Slef)
- [SlefConstraint](../wiki/ships.TypeAlias.SlefConstraint)
- [SlefDiagnosticCode](../wiki/ships.TypeAlias.SlefDiagnosticCode)
- [SlotKind](../wiki/ships.TypeAlias.SlotKind)
- [SlotRestriction](../wiki/ships.TypeAlias.SlotRestriction)
- [StandardLoad](../wiki/ships.TypeAlias.StandardLoad)
- [ThrusterLoad](../wiki/ships.TypeAlias.ThrusterLoad)

## Variables

- [BLUEPRINTS](../wiki/ships.Variable.BLUEPRINTS)
- [ENGINEERING\_OPTION\_GROUPS](../wiki/ships.Variable.ENGINEERING_OPTION_GROUPS)
- [EXPERIMENTAL\_EFFECTS](../wiki/ships.Variable.EXPERIMENTAL_EFFECTS)
- [OUTFITTING\_FAMILIES](../wiki/ships.Variable.OUTFITTING_FAMILIES)
- [OVERHEAT\_HEAT\_LEVEL](../wiki/ships.Variable.OVERHEAT_HEAT_LEVEL)
- [PRE\_ENGINEERED\_MODULES](../wiki/ships.Variable.PRE_ENGINEERED_MODULES)
- [SHIP\_GUNSIGHTS](../wiki/ships.Variable.SHIP_GUNSIGHTS)
- [SHIP\_MODULE\_LIMITS](../wiki/ships.Variable.SHIP_MODULE_LIMITS)
- [SHIPS](../wiki/ships.Variable.SHIPS)
- [SLOT\_RESTRICTION\_LABELS](../wiki/ships.Variable.SLOT_RESTRICTION_LABELS)

## Functions

- [ammunitionCapacity](../wiki/ships.Function.ammunitionCapacity)
- [armourMetrics](../wiki/ships.Function.armourMetrics)
- [armourPiercingFactor](../wiki/ships.Function.armourPiercingFactor)
- [calculateCargoCapacity](../wiki/ships.Function.calculateCargoCapacity)
- [calculateFuelCapacity](../wiki/ships.Function.calculateFuelCapacity)
- [calculateModuleLimits](../wiki/ships.Function.calculateModuleLimits)
- [calculatePassengerCapacity](../wiki/ships.Function.calculatePassengerCapacity)
- [calculateUnladenMass](../wiki/ships.Function.calculateUnladenMass)
- [cellBankSummary](../wiki/ships.Function.cellBankSummary)
- [combinedRateOfFire](../wiki/ships.Function.combinedRateOfFire)
- [computeModifiers](../wiki/ships.Function.computeModifiers)
- [damageFalloff](../wiki/ships.Function.damageFalloff)
- [damagePerSecond](../wiki/ships.Function.damagePerSecond)
- [distributorMetrics](../wiki/ships.Function.distributorMetrics)
- [effectiveHitPoints](../wiki/ships.Function.effectiveHitPoints)
- [effectiveWeaponThermalLoad](../wiki/ships.Function.effectiveWeaponThermalLoad)
- [energyPerSecond](../wiki/ships.Function.energyPerSecond)
- [enumerateSlots](../wiki/ships.Function.enumerateSlots)
- [equilibriumHeatLevel](../wiki/ships.Function.equilibriumHeatLevel)
- [frameShiftDriveMassFactor](../wiki/ships.Function.frameShiftDriveMassFactor)
- [fuelPerJump](../wiki/ships.Function.fuelPerJump)
- [getBlueprint](../wiki/ships.Function.getBlueprint)
- [getBlueprintGrade](../wiki/ships.Function.getBlueprintGrade)
- [getBlueprintsForModule](../wiki/ships.Function.getBlueprintsForModule)
- [getBulkheadsForShip](../wiki/ships.Function.getBulkheadsForShip)
- [getEngineeringGroup](../wiki/ships.Function.getEngineeringGroup)
- [getExperimentalEffect](../wiki/ships.Function.getExperimentalEffect)
- [getExperimentalsForBlueprint](../wiki/ships.Function.getExperimentalsForBlueprint)
- [getExperimentalsForModule](../wiki/ships.Function.getExperimentalsForModule)
- [getLoadoutModifier](../wiki/ships.Function.getLoadoutModifier)
- [getMenuBlueprintForModule](../wiki/ships.Function.getMenuBlueprintForModule)
- [getModuleBySymbol](../wiki/ships.Function.getModuleBySymbol)
- [getModulesByName](../wiki/ships.Function.getModulesByName)
- [getPreEngineeredJournalModifiers](../wiki/ships.Function.getPreEngineeredJournalModifiers)
- [getPreEngineeredModifiers](../wiki/ships.Function.getPreEngineeredModifiers)
- [getPreEngineeredStats](../wiki/ships.Function.getPreEngineeredStats)
- [getPreEngineeredVariants](../wiki/ships.Function.getPreEngineeredVariants)
- [getShipByName](../wiki/ships.Function.getShipByName)
- [getShipBySymbol](../wiki/ships.Function.getShipBySymbol)
- [getShipGunsight](../wiki/ships.Function.getShipGunsight)
- [getShipSlots](../wiki/ships.Function.getShipSlots)
- [getSourceModuleValue](../wiki/ships.Function.getSourceModuleValue)
- [hasFrameShiftDriveJumpStats](../wiki/ships.Function.hasFrameShiftDriveJumpStats)
- [hasMassCurveStats](../wiki/ships.Function.hasMassCurveStats)
- [hasPowerDistributorStats](../wiki/ships.Function.hasPowerDistributorStats)
- [hasPowerGenerationStats](../wiki/ships.Function.hasPowerGenerationStats)
- [hasShieldRegenerationStats](../wiki/ships.Function.hasShieldRegenerationStats)
- [hasWeaponDamageStats](../wiki/ships.Function.hasWeaponDamageStats)
- [heatLevelAtTime](../wiki/ships.Function.heatLevelAtTime)
- [heatMetrics](../wiki/ships.Function.heatMetrics)
- [heatPerSecond](../wiki/ships.Function.heatPerSecond)
- [identifyPreEngineeredVariant](../wiki/ships.Function.identifyPreEngineeredVariant)
- [inspectSlef](../wiki/ships.Function.inspectSlef)
- [isPreEngineered](../wiki/ships.Function.isPreEngineered)
- [mapDamageTypes](../wiki/ships.Function.mapDamageTypes)
- [mobilityCapacitorMetrics](../wiki/ships.Function.mobilityCapacitorMetrics)
- [mobilityMetrics](../wiki/ships.Function.mobilityMetrics)
- [parseSlef](../wiki/ships.Function.parseSlef)
- [parseSlotName](../wiki/ships.Function.parseSlotName)
- [powerBudget](../wiki/ships.Function.powerBudget)
- [projectGunsight](../wiki/ships.Function.projectGunsight)
- [resolveBlueprintForModule](../wiki/ships.Function.resolveBlueprintForModule)
- [secondsToHeatLevel](../wiki/ships.Function.secondsToHeatLevel)
- [shieldCapacitorMetrics](../wiki/ships.Function.shieldCapacitorMetrics)
- [shieldMassCurveMultiplier](../wiki/ships.Function.shieldMassCurveMultiplier)
- [shieldMetrics](../wiki/ships.Function.shieldMetrics)
- [shieldRecovery](../wiki/ships.Function.shieldRecovery)
- [shieldStrength](../wiki/ships.Function.shieldStrength)
- [singleJumpRange](../wiki/ships.Function.singleJumpRange)
- [sourcePurchaseFromLoadout](../wiki/ships.Function.sourcePurchaseFromLoadout)
- [splitDamage](../wiki/ships.Function.splitDamage)
- [stackArmourResistance](../wiki/ships.Function.stackArmourResistance)
- [stackShieldResistance](../wiki/ships.Function.stackShieldResistance)
- [stringifySlef](../wiki/ships.Function.stringifySlef)
- [sumMaterials](../wiki/ships.Function.sumMaterials)
- [sumSourceModuleValues](../wiki/ships.Function.sumSourceModuleValues)
- [sumWeaponMetrics](../wiki/ships.Function.sumWeaponMetrics)
- [sustainedDamagePerSecond](../wiki/ships.Function.sustainedDamagePerSecond)
- [sustainedFireFactor](../wiki/ships.Function.sustainedFireFactor)
- [systemsResistance](../wiki/ships.Function.systemsResistance)
- [thrusterMassCurveMultiplier](../wiki/ships.Function.thrusterMassCurveMultiplier)
- [toSlef](../wiki/ships.Function.toSlef)
- [totalRange](../wiki/ships.Function.totalRange)
- [unresolvedModifiers](../wiki/ships.Function.unresolvedModifiers)
- [validateLoadout](../wiki/ships.Function.validateLoadout)
- [weaponMetrics](../wiki/ships.Function.weaponMetrics)
- [weaponsCapacitorMetrics](../wiki/ships.Function.weaponsCapacitorMetrics)
