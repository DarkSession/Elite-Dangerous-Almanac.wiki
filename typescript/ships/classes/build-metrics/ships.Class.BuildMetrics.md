[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / BuildMetrics

# Class: BuildMetrics

Defined in: [src/ships/build-metrics.ts:407](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L407)

Every figure a fitted build can be asked for.

## Member index

- **Attach** — [of](#of).
- **Jump** — [frameShiftDrive](#frameshiftdrive), [frameShiftDriveMassFactor](../wiki/ships.Function.frameShiftDriveMassFactor),
  [maxJumpRange](#maxjumprange), [jumpRange](#jumprange), [ladenJumpRange](#ladenjumprange), [fuelPerJump](../wiki/ships.Function.fuelPerJump),
  [totalRange](../wiki/ships.Function.totalRange), [jumpRangeSummary](#jumprangesummary), [standardLoadResult](#standardloadresult).
- **Mass and cost** — [buildMass](#buildmass), [buildCost](#buildcost).
- **Power and heat** — [powerBudget](../wiki/ships.Function.powerBudget), [heatMetricsResult](#heatmetricsresult).
- **Mobility** — [thrusters](#thrusters), [mobilityMetricsResult](#mobilitymetricsresult),
  [mobilityCapacitorMetricsResult](#mobilitycapacitormetricsresult).
- **Defence** — [armourMetrics](../wiki/ships.Function.armourMetrics), [shieldMetricsResult](#shieldmetricsresult),
  [shieldCapacitorMetricsResult](#shieldcapacitormetricsresult), [shieldRecoveryResult](#shieldrecoveryresult), [cellBanks](#cellbanks).
- **Offence** — [weaponMetrics](../wiki/ships.Function.weaponMetrics), [weaponsCapacitorMetrics](../wiki/ships.Function.weaponsCapacitorMetrics),
  [distributorMetricsResult](#distributormetricsresult).

Every member is a method. Nothing here is a fact the fit already carries — each one
computes from build state — so there are no properties to confuse with them.

## Methods

### armourMetrics()

> **armourMetrics**(): [`ArmourMetrics`](../wiki/ships.Interface.ArmourMetrics)

Defined in: [src/ships/build-metrics.ts:1045](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L1045)

The build's armour: hull hit points, the bulkhead and reinforcement each
contribute, and the effective resistances.

#### Returns

[`ArmourMetrics`](../wiki/ships.Interface.ArmourMetrics)

The [ArmourMetrics](../wiki/ships.Interface.ArmourMetrics), read off the fitted bulkhead.

#### Example

```ts
import type { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';

declare const metrics: BuildMetrics;

const hull = metrics.armourMetrics();
hull.hitPoints; // -> total hull points
hull.resistances.explosive; // -> lightweight alloy is explosively weak
hull.effectiveHitPoints.thermal; // -> thermal damage the hull can soak
```

***

### buildCost()

> **buildCost**(): [`BuildCost`](../wiki/ships.Interface.BuildCost)

Defined in: [src/ships/build-metrics.ts:770](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L770)

Price the whole build from the catalogues: shop credits, Merc Coin and the
engineering materials its modifications consume.

No modification is charged twice. A Mercenary article arrives at the grade it was sold at,
so only the climb above that grade bills materials and further Merc Coin, and an
experimental effect the article came with is free while one added on top is not. A
fixed reward article — festive, Guardian, community-goal — identifies a recipe it
was never rolled from, so it contributes no materials at all.

#### Returns

[`BuildCost`](../wiki/ships.Interface.BuildCost)

A frozen [BuildCost](../wiki/ships.Interface.BuildCost). `credits.modules`, `credits.total` and
`credits.rebuy` are lower bounds while [BuildCredits.unpriced](../wiki/ships.Interface.BuildCredits#unpriced) is non-empty;
built-in hull fittings are free rather than unpriced.

#### Remarks

This is the one place the build metrics read the material and Merc Coin cost
catalogues; import
[getBlueprintCost](../wiki/ships.blueprint-costs.Function.getBlueprintCost) and
[getExperimentalEffectCost](../wiki/ships.experimental-effect-costs.Function.getExperimentalEffectCost)
directly to price one recipe without a build.

#### Examples

```ts
import { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';
import { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

const build = ShipLoadout.default('Anaconda');
BuildMetrics.of(build).buildCost().credits.hull; // -> 142456440
build.applyBlueprint('FrameShiftDrive', 'FSD_LongRange', { grade: 5 });
BuildMetrics.of(build)
    .buildCost()
    .materials.find((material) => material.symbol === 'Arsenic')?.count; // -> 5
```

```ts
import { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';
import { getPreEngineeredVariants } from '@elite-dangerous-almanac/core/ships/pre-engineered';
import { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

const variant = getPreEngineeredVariants('Hpt_Railgun_Fixed_Medium')
    .find((candidate) => candidate.acquisition === 'mercenary')!;
const build = ShipLoadout.default('Python')
    .setPreEngineeredVariant('MediumHardpoint1', variant);
BuildMetrics.of(build).buildCost().mercCoins; // -> 950
```

***

### buildMass()

> **buildMass**(`options?`): [`BuildMass`](../wiki/ships.Interface.BuildMass)

Defined in: [src/ships/build-metrics.ts:711](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L711)

Weigh the whole build: the hull, the fitted modules, and the load on top of them.

#### Parameters

##### options?

[`JumpOptions`](../wiki/ships.Interface.JumpOptions) = `{}`

[JumpOptions](../wiki/ships.Interface.JumpOptions). `fuel` defaults to a full main tank and
`cargo` to `0`, matching [jumpRange](#jumprange) and [mobilityMetricsResult](#mobilitymetricsresult). Pass
a complete [standardLoadResult](#standardloadresult) value to weigh one of the standard loads.

#### Returns

[`BuildMass`](../wiki/ships.Interface.BuildMass)

A frozen [BuildMass](../wiki/ships.Interface.BuildMass), every figure in tonnes.

#### Remarks

The mass companion to [buildCost](#buildcost), answering the same question in tonnes
that that one answers in credits. Every module's mass is post-engineering, so a
Lightweight roll is already in `modules`.

The reserve tank is **not** counted. The main tank is the fuel the drive and the
flight model see, and it is what [jumpRange](#jumprange) and [mobilityMetricsResult](#mobilitymetricsresult)
weigh; the game's statistics panel additionally counts the reserve in the current
mass it displays, so add
[fuelCapacity](../wiki/ships.Class.ShipLoadout#fuelcapacity)`.reserve` to
reproduce that reading.

#### Throws

If fuel or cargo is not finite and non-negative.

#### Example

```ts
import { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';
import { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

const build = ShipLoadout.default('Anaconda');
const mass = BuildMetrics.of(build).buildMass();
mass.hull; // -> 400
mass.modules; // -> 664
mass.total; // -> 1096, a full main tank and an empty hold
BuildMetrics.of(build).buildMass({ cargo: build.cargoCapacity }).total; // -> 1210
```

***

### cellBanks()

> **cellBanks**(): [`CellBankSummary`](../wiki/ships.Interface.CellBankSummary)

Defined in: [src/ships/build-metrics.ts:1018](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L1018)

Every fitted shield cell bank and the usable rearmed reinforcement pool.

Every fitted bank remains in `banks`, where `powered` says whether it is switched
on and its priority group is fed with hardpoints deployed. The totals include only
those powered banks, so a build whose plant is switched off or outdrawn reports
every bank unpowered and zero totals.

#### Returns

[`CellBankSummary`](../wiki/ships.Interface.CellBankSummary)

A frozen [CellBankSummary](../wiki/ships.Interface.CellBankSummary); no banks is an empty list and zero totals.

#### Example

```ts
import type { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';

declare const metrics: BuildMetrics;
metrics.cellBanks().totalRestorable; // -> MJ across every powered fitted cell
```

***

### distributorMetricsResult()

> **distributorMetricsResult**(`options?`): [`CalculationResult`](../wiki/ships.TypeAlias.CalculationResult)\<[`DistributorMetrics`](../wiki/ships.Interface.DistributorMetrics)\>

Defined in: [src/ships/build-metrics.ts:1166](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L1166)

The build's distributor with a diagnostic when it is unavailable.

#### Parameters

##### options?

[`DistributorOptions`](../wiki/ships.Interface.DistributorOptions) = `{}`

SYS, ENG and WEP pips in `[0, 4]`, each defaulting to `4`.

#### Returns

[`CalculationResult`](../wiki/ships.TypeAlias.CalculationResult)\<[`DistributorMetrics`](../wiki/ships.Interface.DistributorMetrics)\>

A complete [DistributorMetrics](../wiki/ships.Interface.DistributorMetrics) value, otherwise `null` plus the
fitted distributor's state: `missing` when none is fitted, `disabled` when it is
switched off, `shed` when the retracted power budget does not feed it, and
`unresolved` when its record does not state all six capacitor figures.

#### Throws

If any pip allocation is outside `[0, 4]` or not finite.

#### Example

```ts
import { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';
import { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

const build = ShipLoadout.default('Anaconda').setModuleEnabled('PowerDistributor', false);
const result = BuildMetrics.of(build).distributorMetricsResult();
result.complete; // -> false
result.issues[0]?.reason; // -> 'disabled'
```

***

### frameShiftDrive()

> **frameShiftDrive**(): [`FrameShiftDriveParams`](../wiki/ships.Interface.FrameShiftDriveParams)

Defined in: [src/ships/build-metrics.ts:458](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L458)

The resolved frame-shift-drive constants for this build — post-engineering,
with any Guardian FSD Booster folded into `jumpBoost`.

#### Returns

[`FrameShiftDriveParams`](../wiki/ships.Interface.FrameShiftDriveParams)

The drive's constants.

#### Throws

If no frame shift drive is fitted, or the fitted drive's
record is missing any of its required jump constants.

***

### frameShiftDriveMassFactor()

> **frameShiftDriveMassFactor**(`options?`): `number`

Defined in: [src/ships/build-metrics.ts:523](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L523)

The fitted frame shift drive's dimensionless mass factor at a chosen load.

#### Parameters

##### options?

[`JumpOptions`](../wiki/ships.Interface.JumpOptions) = `{}`

[JumpOptions](../wiki/ships.Interface.JumpOptions). `fuel` defaults to a full main tank and
`cargo` to `0`.

#### Returns

`number`

`optMass / loadedMass`: `1` at the drive's optimised mass, below `1`
above it and above `1` below it.

#### Remarks

This is the mass term used by the jump equation, not the three-point performance
curve used by thrusters and shield generators. Main-tank fuel contributes to the
loaded mass; the Guardian FSD Booster's additive range does not contribute to the
factor.

#### Throws

If the build has no usable frame shift drive.

#### Throws

If fuel or cargo is not finite and non-negative, or loaded
mass is zero.

#### Example

```ts
import type { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';

declare const metrics: BuildMetrics;
metrics.frameShiftDriveMassFactor({ fuel: 8, cargo: 32 }); // dimensionless
```

***

### fuelPerJump()

> **fuelPerJump**(`distance`, `options?`): `number`

Defined in: [src/ships/build-metrics.ts:584](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L584)

The fuel a single jump of a given distance costs, in tonnes.

#### Parameters

##### distance

`number`

The jump distance, in light-years.

##### options?

[`JumpOptions`](../wiki/ships.Interface.JumpOptions) = `{}`

[JumpOptions](../wiki/ships.Interface.JumpOptions). `fuel` defaults to a full main tank,
`cargo` to `0`.

#### Returns

`number`

Fuel used, in tonnes (capped at the drive's max fuel per jump).

#### Throws

If the build has no usable frame shift drive.

#### Throws

If fuel or cargo is not finite and non-negative.

***

### heatMetricsResult()

> **heatMetricsResult**(): [`CalculationResult`](../wiki/ships.TypeAlias.CalculationResult)\<[`HeatMetrics`](../wiki/ships.Interface.HeatMetrics)\>

Defined in: [src/ships/build-metrics.ts:873](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L873)

The build's heat with a diagnostic when its power plant is unavailable.

#### Returns

[`CalculationResult`](../wiki/ships.TypeAlias.CalculationResult)\<[`HeatMetrics`](../wiki/ships.Interface.HeatMetrics)\>

A complete [HeatMetrics](../wiki/ships.Interface.HeatMetrics) value, otherwise `null` plus the fitted
power plant's state: `missing` when none is fitted, `disabled` when it is
switched off, and `unresolved` when its record does not state a heat efficiency.

#### Example

```ts
import type { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';

declare const metrics: BuildMetrics;
const result = metrics.heatMetricsResult();
if (result.complete) result.value.idle.gauge; // 0 to 1
else result.issues[0].reason; // unavailable-state discriminator
```

***

### jumpRange()

> **jumpRange**(`options?`): `number`

Defined in: [src/ships/build-metrics.ts:555](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L555)

The range of a single jump for a chosen fuel and cargo load, in light-years.

#### Parameters

##### options?

[`JumpOptions`](../wiki/ships.Interface.JumpOptions) = `{}`

[JumpOptions](../wiki/ships.Interface.JumpOptions). `fuel` defaults to a full main tank,
`cargo` to `0`.

#### Returns

`number`

The jump's range, in light-years.

#### Throws

If the build has no usable frame shift drive.

#### Throws

If fuel or cargo is not finite and non-negative.

***

### jumpRangeSummary()

> **jumpRangeSummary**(): [`JumpRangeSummary`](../wiki/ships.Interface.JumpRangeSummary)

Defined in: [src/ships/build-metrics.ts:664](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L664)

Every jump figure at once — best, unladen, laden, and each load's total.

#### Returns

[`JumpRangeSummary`](../wiki/ships.Interface.JumpRangeSummary)

The [JumpRangeSummary](../wiki/ships.Interface.JumpRangeSummary). Single-jump figures and each total's
`range` are in light-years. For a partial load, call [jumpRange](#jumprange) for one
jump or [totalRange](../wiki/ships.Function.totalRange) for every jump with the `fuel` and `cargo` you
actually have.

#### Throws

If the build has no usable frame shift drive.

#### Example

```ts
import type { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';

declare const metrics: BuildMetrics;

const jumps = metrics.jumpRangeSummary();
jumps.max; // -> 97.45  (one jump's fuel, empty hold)
jumps.laden; // -> the range with the hold full
jumps.totalMax.jumps; // the best jump expressed as a total
```

***

### ladenJumpRange()

> **ladenJumpRange**(): `number`

Defined in: [src/ships/build-metrics.ts:570](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L570)

Single-jump range on a full tank with a full cargo hold, in light-years.

#### Returns

`number`

The jump's range, in light-years.

#### Throws

If the build has no usable frame shift drive.

***

### loadout()

> **loadout**(): [`ShipLoadout`](../wiki/ships.Class.ShipLoadout)

Defined in: [src/ships/build-metrics.ts:446](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L446)

The build this view reads.

#### Returns

[`ShipLoadout`](../wiki/ships.Class.ShipLoadout)

The same [ShipLoadout](../wiki/ships.Class.ShipLoadout) that was
passed to [of](#of) — the aggregate figures, the slots and the editors are all on
it.

***

### maxJumpRange()

> **maxJumpRange**(): `number`

Defined in: [src/ships/build-metrics.ts:541](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L541)

Best single-jump range, in light-years — no cargo, and exactly one jump's fuel
aboard (the lightest the ship jumps). This is the figure the game and EDSY label
"maximum jump range".

#### Returns

`number`

The best single jump, in light-years, or `0` for a capture that states a
main tank of `0`.

#### Throws

If the build has no usable frame shift drive.

***

### mobilityCapacitorMetricsResult()

> **mobilityCapacitorMetricsResult**(`options?`): [`CalculationResult`](../wiki/ships.TypeAlias.CalculationResult)\<[`MobilityCapacitorMetrics`](../wiki/ships.Interface.MobilityCapacitorMetrics)\>

Defined in: [src/ships/build-metrics.ts:925](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L925)

The build's ENG capacitor with a diagnostic when its thrusters or retracted power
supply is unavailable.

#### Parameters

##### options?

[`MobilityCapacitorOptions`](../wiki/ships.Interface.MobilityCapacitorOptions) = `{}`

[MobilityCapacitorOptions](../wiki/ships.Interface.MobilityCapacitorOptions).

#### Returns

[`CalculationResult`](../wiki/ships.TypeAlias.CalculationResult)\<[`MobilityCapacitorMetrics`](../wiki/ships.Interface.MobilityCapacitorMetrics)\>

A complete [MobilityCapacitorMetrics](../wiki/ships.Interface.MobilityCapacitorMetrics) value, otherwise `null` plus
the input or fitted-module state that prevented the calculation — the same
diagnostics [mobilityMetricsResult](#mobilitymetricsresult) reports, since the two read one build.

#### Throws

If fuel or cargo is not finite and non-negative, or
`enginesPips` is outside `[0, 4]`.

#### Example

```ts
import { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';
import { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

const grounded = ShipLoadout.default('SideWinder').setModuleEnabled('MainEngines', false);
const result = BuildMetrics.of(grounded).mobilityCapacitorMetricsResult();
result.issues[0]?.reason; // -> 'disabled'
```

***

### mobilityMetricsResult()

> **mobilityMetricsResult**(`options?`): [`CalculationResult`](../wiki/ships.TypeAlias.CalculationResult)\<[`MobilityMetrics`](../wiki/ships.Interface.MobilityMetrics)\>

Defined in: [src/ships/build-metrics.ts:901](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L901)

The build's mobility with a diagnostic when its thrusters or retracted power
supply is unavailable.

#### Parameters

##### options?

[`JumpOptions`](../wiki/ships.Interface.JumpOptions) = `{}`

Fuel defaults to a full main tank and cargo to `0`.

#### Returns

[`CalculationResult`](../wiki/ships.TypeAlias.CalculationResult)\<[`MobilityMetrics`](../wiki/ships.Interface.MobilityMetrics)\>

A complete [MobilityMetrics](../wiki/ships.Interface.MobilityMetrics) value, otherwise `null` plus the input
or fitted-module state that prevented the calculation.

#### Throws

If fuel or cargo is not finite and non-negative.

#### Example

```ts
import type { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';

declare const metrics: BuildMetrics;
const result = metrics.mobilityMetricsResult();
if (result.complete) result.value.speed; // metres per second
else result.issues[0].reason; // unavailable-state discriminator
```

***

### powerBudget()

> **powerBudget**(): [`PowerBudget`](../wiki/ships.Interface.PowerBudget)

Defined in: [src/ships/build-metrics.ts:847](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L847)

The build's power budget: what the plant makes, what the modules draw with
hardpoints retracted and deployed, and which priority groups stay lit.

Draws are post-engineering, modules switched off in the journal are skipped, and
weapons (plus the utility fittings that are not always powered) count only
towards the deployed total.

#### Returns

[`PowerBudget`](../wiki/ships.Interface.PowerBudget)

The [PowerBudget](../wiki/ships.Interface.PowerBudget). `consumers` includes modules with positive
draw; passive and zero-draw fittings are absent.

#### Throws

If a power capacity or module draw is negative or not finite.

#### Example

```ts
import type { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';

declare const metrics: BuildMetrics;

const power = metrics.powerBudget();
power.available; // -> 20.4 MW generated
power.deployed; // -> 19.02 MW drawn, hardpoints out
power.withinBudget; // -> true
power.bands[4]?.poweredDeployed; // -> is priority group 5 still lit?
```

***

### shieldCapacitorMetricsResult()

> **shieldCapacitorMetricsResult**(`options?`): [`CalculationResult`](../wiki/ships.TypeAlias.CalculationResult)\<[`ShieldCapacitorMetrics`](../wiki/ships.Interface.ShieldCapacitorMetrics)\>

Defined in: [src/ships/build-metrics.ts:972](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L972)

The build's SYS capacitor with a diagnostic when its generator, retracted power
supply or distributor record is unavailable.

#### Parameters

##### options?

[`ShieldCapacitorOptions`](../wiki/ships.Interface.ShieldCapacitorOptions) = `{}`

[ShieldCapacitorOptions](../wiki/ships.Interface.ShieldCapacitorOptions). `systemsPips` defaults to `4`.

#### Returns

[`CalculationResult`](../wiki/ships.TypeAlias.CalculationResult)\<[`ShieldCapacitorMetrics`](../wiki/ships.Interface.ShieldCapacitorMetrics)\>

A complete [ShieldCapacitorMetrics](../wiki/ships.Interface.ShieldCapacitorMetrics) value, otherwise `null` plus
the input or fitted-module state that prevented the calculation: the shield
diagnostics [shieldMetricsResult](#shieldmetricsresult) reports, plus
`powerDistributor`/`unresolved` for a fitted distributor whose record does not
state its SYS capacity or recharge.

#### Throws

If `systemsPips` is outside `[0, 4]` or not finite.

#### Example

```ts
import { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';
import { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

const unshielded = ShipLoadout.default('SideWinder').removeModule('Slot01_Size2');
const result = BuildMetrics.of(unshielded).shieldCapacitorMetricsResult();
result.issues[0]?.reason; // -> 'missing'
```

***

### shieldMetricsResult()

> **shieldMetricsResult**(): [`CalculationResult`](../wiki/ships.TypeAlias.CalculationResult)\<[`ShieldMetrics`](../wiki/ships.Interface.ShieldMetrics)\>

Defined in: [src/ships/build-metrics.ts:947](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L947)

The build's shields with a diagnostic when its hull, generator or retracted
power supply is unavailable.

#### Returns

[`CalculationResult`](../wiki/ships.TypeAlias.CalculationResult)\<[`ShieldMetrics`](../wiki/ships.Interface.ShieldMetrics)\>

A complete [ShieldMetrics](../wiki/ships.Interface.ShieldMetrics) value, otherwise `null` plus the input
or fitted-module state that prevented the calculation.

#### Example

```ts
import type { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';

declare const metrics: BuildMetrics;
const result = metrics.shieldMetricsResult();
if (result.complete) result.value.strength; // megajoules
else result.issues[0].reason; // unavailable-state discriminator
```

***

### shieldRecoveryResult()

> **shieldRecoveryResult**(`options?`): [`CalculationResult`](../wiki/ships.TypeAlias.CalculationResult)\<[`ShieldRecovery`](../wiki/ships.Interface.ShieldRecovery)\>

Defined in: [src/ships/build-metrics.ts:997](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L997)

The build's shield recovery with a diagnostic when its hull, generator or
retracted power supply is unavailable.

#### Parameters

##### options?

[`ShieldRecoveryOptions`](../wiki/ships.Interface.ShieldRecoveryOptions) = `{}`

[ShieldRecoveryOptions](../wiki/ships.Interface.ShieldRecoveryOptions). SYS pips in `[0, 4]`, defaulting
to `4`.

#### Returns

[`CalculationResult`](../wiki/ships.TypeAlias.CalculationResult)\<[`ShieldRecovery`](../wiki/ships.Interface.ShieldRecovery)\>

A complete [ShieldRecovery](../wiki/ships.Interface.ShieldRecovery) value, otherwise `null` plus the input
or fitted-module state that prevented the calculation.

#### Throws

If `systemsPips` is outside `[0, 4]` or not finite.

#### Example

```ts
import type { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';

declare const metrics: BuildMetrics;
const result = metrics.shieldRecoveryResult();
if (result.complete) result.value.recoveryTime; // seconds
else result.issues[0].reason; // unavailable-state discriminator
```

***

### standardLoadResult()

> **standardLoadResult**(`load`): [`CalculationResult`](../wiki/ships.TypeAlias.CalculationResult)\<[`StandardLoadInputs`](../wiki/ships.Interface.StandardLoadInputs)\>

Defined in: [src/ships/build-metrics.ts:640](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L640)

Resolve one of the package's standard load conditions for jump and mobility views.

#### Parameters

##### load

[`StandardLoad`](../wiki/ships.TypeAlias.StandardLoad)

`'maximum'` for one jump's fuel and no cargo, `'unladen'` for a
full main tank and no cargo, or `'laden'` for a full main tank and full hold.

#### Returns

[`CalculationResult`](../wiki/ships.TypeAlias.CalculationResult)\<[`StandardLoadInputs`](../wiki/ships.Interface.StandardLoadInputs)\>

The fuel and cargo carried, and the [StandardLoadInputs.mass](../wiki/ships.Interface.StandardLoadInputs#mass) the
ship weighs carrying them, all in tonnes. Only `'maximum'` can come back
incomplete: it validates the whole fitted drive, jump booster included, so a
complete one can be passed straight to [jumpRange](#jumprange).

#### Throws

If `load` is not a recognised standard load.

#### Example

```ts
import type { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';

declare const metrics: BuildMetrics;
const load = metrics.standardLoadResult('maximum');
if (load.complete) metrics.mobilityCapacitorMetricsResult({ ...load.value, enginesPips: 2 });
```

***

### thrusters()

> **thrusters**(): [`ThrusterParams`](../wiki/ships.Interface.ThrusterParams) \| `null`

Defined in: [src/ships/build-metrics.ts:496](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L496)

The fitted thrusters' post-engineering mass curve, or `null` when the build has
none — the thruster counterpart of [frameShiftDrive](#frameshiftdrive).

#### Returns

[`ThrusterParams`](../wiki/ships.Interface.ThrusterParams) \| `null`

#### Remarks

A [ThrusterParams](../wiki/ships.Interface.ThrusterParams) carries the three masses the
curve is defined over and the multiplier at each, plus the separate `speedCurve`
and `rotationCurve` an enhanced-performance thruster refines them with. Pass it
straight to
[thrusterMassCurveMultiplier](../wiki/ships.Function.thrusterMassCurveMultiplier) for the
multiplier at a mass of your own, or read `optMass` and `maxMass` against
[loadedMass](../wiki/ships.Interface.MobilityMetrics#loadedmass) for where this build sits
on the curve.

This is the fitted article's curve, so a switched-off or shed thruster still has
one; [mobilityMetricsResult](#mobilitymetricsresult) is what judges whether the build can use it.
It answers `null` rather than throwing — unlike [frameShiftDrive](#frameshiftdrive), which the
jump equation cannot do without — when no thrusters are fitted or the fitted
record carries no complete curve.

#### Example

```ts
import { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';
import { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

const metrics = BuildMetrics.of(ShipLoadout.default('Anaconda'));
metrics.thrusters()?.optMass; // -> 1440, tonnes
metrics.thrusters()?.maxMass; // -> 2160, past which the ship does not move at all
```

***

### totalRange()

> **totalRange**(`options?`): [`TotalRangeDetails`](../wiki/ships.Interface.TotalRangeDetails)

Defined in: [src/ships/build-metrics.ts:612](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L612)

Total range and jump count for a chosen fuel and cargo load.

#### Parameters

##### options?

[`JumpOptions`](../wiki/ships.Interface.JumpOptions) = `{}`

[JumpOptions](../wiki/ships.Interface.JumpOptions). `fuel` defaults to a full main tank,
`cargo` to `0`.

#### Returns

[`TotalRangeDetails`](../wiki/ships.Interface.TotalRangeDetails)

Summed range in light-years and the jumps made before the tank is empty.

#### Throws

If the build has no usable frame shift drive.

#### Throws

If fuel or cargo is not finite and non-negative, or the
fuel load would require more than 100,000 jumps.

#### Example

```ts
import type { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';

declare const metrics: BuildMetrics;
metrics.totalRange().jumps; // jumps available from one full main tank
metrics.totalRange({ fuel: 8, cargo: 32 }).range; // range for that partial load
```

***

### weaponMetrics()

> **weaponMetrics**(): [`BuildWeaponMetrics`](../wiki/ships.Interface.BuildWeaponMetrics)

Defined in: [src/ships/build-metrics.ts:1076](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L1076)

The build's firepower: DPS, sustained DPS, weapons-capacitor draw, heat and power
draw for every fitted weapon, plus the totals.

Every figure is post-engineering. A weapon switched off in the journal is still
listed — with its own metrics — but left out of the totals.

#### Returns

[`BuildWeaponMetrics`](../wiki/ships.Interface.BuildWeaponMetrics)

The [BuildWeaponMetrics](../wiki/ships.Interface.BuildWeaponMetrics).

#### Example

```ts
import type { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';

declare const metrics: BuildMetrics;

const guns = metrics.weaponMetrics();
guns.total.damagePerSecond; // -> burst DPS across the hardpoints
guns.total.sustainedDamagePerSecond; // -> with reloads folded in
guns.total.energyPerSecond; // -> MW asked of the WEP capacitor
guns.total.powerDraw; // -> MW asked of the power plant when deployed
guns.weapons[0]?.metrics.damageByType.thermal;
guns.weapons[0]?.maximumRange; // post-engineering metres, when known
guns.weapons[0]?.armourPiercing; // post-engineering rating, when known
guns.weapons[0]?.ammunition?.total; // -> rounds aboard when fully rearmed
```

***

### weaponsCapacitorMetrics()

> **weaponsCapacitorMetrics**(`options?`): [`WeaponsCapacitorMetrics`](../wiki/ships.Interface.WeaponsCapacitorMetrics)

Defined in: [src/ships/build-metrics.ts:1130](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L1130)

WEP-capacitor recharge and endurance while every powered weapon fires.

#### Parameters

##### options?

[`WeaponsOptions`](../wiki/ships.Interface.WeaponsOptions) = `{}`

WEP pips in `[0, 4]`, defaulting to `4`.

#### Returns

[`WeaponsCapacitorMetrics`](../wiki/ships.Interface.WeaponsCapacitorMetrics)

Actual recharge, sustained draw, net drain and seconds from full to
empty. The deployed power budget is applied to the distributor and weapons, so a
module the plant sheds contributes nothing. With no powered distributor, capacity
and recharge are zero. A load that draws no more than recharge reports
`Infinity` for `timeToDrain`.

#### Throws

If `weaponsPips` is outside `[0, 4]` or not finite.

#### Example

```ts
import type { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';

declare const metrics: BuildMetrics;
metrics.weaponsCapacitorMetrics({ weaponsPips: 2 }).timeToDrain; // seconds
```

***

### of()

> `static` **of**(`build`): `BuildMetrics`

Defined in: [src/ships/build-metrics.ts:435](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L435)

Attach a metrics view to a build.

#### Parameters

##### build

[`ShipLoadout`](../wiki/ships.Class.ShipLoadout)

The build to read. The view holds it rather than copying it, so
later edits are visible to every subsequent call.

#### Returns

`BuildMetrics`

The view.

#### Throws

If `build` is not a [ShipLoadout](../wiki/ships.Class.ShipLoadout).

#### Example

```ts
import { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';
import { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

const build = ShipLoadout.default('Anaconda');
const metrics = BuildMetrics.of(build);
metrics.buildMass().modules; // -> 664
build.removeModule('Slot03_Size6'); // unfit the 40 t shield generator
metrics.buildMass().modules; // -> 624, the same view reading the edited build
```
