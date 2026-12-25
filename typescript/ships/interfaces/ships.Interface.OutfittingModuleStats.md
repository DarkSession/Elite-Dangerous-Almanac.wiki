[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / OutfittingModuleStats

# Interface: OutfittingModuleStats

Defined in: [src/ships/modules.ts:540](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L540)

Sparse performance and capability fields carried by an outfitting module.

## Remarks

Every field is optional because no module family uses every stat. Use the guards in
`./module-capabilities` when a calculation needs a complete group. The interface is
also useful for functions that accept or return engineered stat snapshots without
requiring a module's identity fields. Masses are tonnes, power is megawatts, jump
ranges are light-years, and weapon ranges are metres.

## Example

```ts
import type { OutfittingModuleStats } from '@elite-dangerous-almanac/core/ships/modules';

const engineered: OutfittingModuleStats = { mass: 18.4, powerDraw: 0.69 };
```

## Extended by

- [`OutfittingModule`](../wiki/ships.Interface.OutfittingModule)

## Properties

### alwaysPowered?

> `readonly` `optional` **alwaysPowered?**: `boolean`

Defined in: [src/ships/modules.ts:797](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L797)

`true` when a hardpoint-mounted module draws its power continuously.

#### Remarks

Weapons and most utility fittings only draw power while the hardpoints are
deployed; shield boosters, chaff, heat sinks, point defence, caustic sinks and
shutdown field neutralisers draw theirs all the time, and carry this flag.
Absent on every `core`/`internal` module, which are always powered anyway.
See [powerDraw](../wiki/ships.Interface.OutfittingModule#powerdraw) and `./power`.

***

### ammoMaximum?

> `readonly` `optional` **ammoMaximum?**: `number`

Defined in: [src/ships/modules.ts:854](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L854)

Reserve rounds to reload from — the magazine is *not* counted in it, exactly as the
journal's `AmmoInHopper` does not count it. Absent beside a [clipSize](../wiki/ships.Interface.OutfittingModule#clipsize) means
nothing limits the refills (the mining Abrasion Blaster); absent beside no clip
either means the module takes no ammunition at all, as the lasers do.

***

### armourPiercing?

> `readonly` `optional` **armourPiercing?**: `number`

Defined in: [src/ships/modules.ts:871](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L871)

Armour piercing rating. Damage to a hull is scaled by
`min(1, armourPiercing / hardness)` against a hull of that [Ship.hardness](../wiki/ships.Interface.Ship#hardness).

***

### bootTime?

> `readonly` `optional` **bootTime?**: `number`

Defined in: [src/ships/modules.ts:551](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L551)

Boot time from power-on, in seconds.

***

### burstInterval?

> `readonly` `optional` **burstInterval?**: `number`

Defined in: [src/ships/modules.ts:832](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L832)

Seconds between shots — between *bursts* on a burst-fire weapon.

***

### burstRateOfFire?

> `readonly` `optional` **burstRateOfFire?**: `number`

Defined in: [src/ships/modules.ts:836](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L836)

Shots per second *within* a burst.

***

### burstRounds?

> `readonly` `optional` **burstRounds?**: `number`

Defined in: [src/ships/modules.ts:834](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L834)

Shots in one burst. Absent (or `1`) on a weapon that does not fire in bursts.

***

### cabinCapacity?

> `readonly` `optional` **cabinCapacity?**: `number`

Defined in: [src/ships/modules.ts:662](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L662)

Passenger cabin: capacity, in passenger berths.

***

### cargoCapacity?

> `readonly` `optional` **cargoCapacity?**: `number`

Defined in: [src/ships/modules.ts:660](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L660)

Cargo rack: capacity, in tonnes.

***

### causticResistance?

> `readonly` `optional` **causticResistance?**: `number`

Defined in: [src/ships/modules.ts:697](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L697)

Caustic resistance, as a fraction (negative is a weakness).

***

### chargeTime?

> `readonly` `optional` **chargeTime?**: `number`

Defined in: [src/ships/modules.ts:838](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L838)

Seconds spent charging before a shot (rail guns), if any.

***

### clipSize?

> `readonly` `optional` **clipSize?**: `number`

Defined in: [src/ships/modules.ts:847](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L847)

Rounds in a clip before reloading. Absent on weapons that never reload.

#### Remarks

A capacity, and the largest `AmmoInClip` a journal can report for the module.
`ammunitionCapacity` in `./ammunition` reads it together with
[OutfittingModule.ammoMaximum](../wiki/ships.Interface.OutfittingModule#ammomaximum).

***

### damage?

> `readonly` `optional` **damage?**: `number`

Defined in: [src/ships/modules.ts:807](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L807)

Damage per round — or per second on a continuous-fire (beam) weapon.

***

### damageComponents?

> `readonly` `optional` **damageComponents?**: [`DamageComponents`](../wiki/ships.Interface.DamageComponents)

Defined in: [src/ships/modules.ts:815](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L815)

Exact damage amounts when in-game verification exposes distinct components.
On effective fitted stats these scale with engineered total damage, and are absent
when engineering converts the weapon to a new fractional damage distribution.

***

### damageDistribution?

> `readonly` `optional` **damageDistribution?**: [`DamageDistribution`](../wiki/ships.Interface.DamageDistribution)

Defined in: [src/ships/modules.ts:809](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L809)

How `damage` splits across the damage types.

***

### distributorDraw?

> `readonly` `optional` **distributorDraw?**: `number`

Defined in: [src/ships/modules.ts:864](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L864)

Weapons-capacitor draw, in megawatts — per shot, or per second on a
continuous-fire weapon. Shield generators carry it too, as the systems-capacitor
cost of one MJ per second of regeneration — the stat the journal calls
`EnergyPerRegen` rather than `DistributorDraw`, and the one Hi-Cap, Lo-draw and
Force Block move.

***

### engineeringLocked?

> `readonly` `optional` **engineeringLocked?**: `boolean`

Defined in: [src/ships/modules.ts:717](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L717)

Whether this particular resolved article accepts no further engineering.

#### Remarks

Stock module catalogues omit this field. `getPreEngineeredStats` sets it on final
pre-engineered Guardian weapons so a fitted article exposes an empty engineering
menu and rejects both blueprints and experimental effects.

***

### engineHeatRate?

> `readonly` `optional` **engineHeatRate?**: `number`

Defined in: [src/ships/modules.ts:586](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L586)

Thrusters: waste heat generated per second at top speed.

#### Remarks

The stat the journal calls `EngineHeatRate` — every Dirty Drive Tuning roll
raises it and every Clean Drive roll lowers it. Frontier's own units: a bare
number the ship's heat model consumes, not a temperature or a percentage.

***

### enginesCapacity?

> `readonly` `optional` **enginesCapacity?**: `number`

Defined in: [src/ships/modules.ts:647](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L647)

Power distributor: ENG capacitor capacity.

***

### enginesRecharge?

> `readonly` `optional` **enginesRecharge?**: `number`

Defined in: [src/ships/modules.ts:649](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L649)

Power distributor: maximum ENG recharge at four pips, in megajoules per second.

***

### explosiveResistance?

> `readonly` `optional` **explosiveResistance?**: `number`

Defined in: [src/ships/modules.ts:695](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L695)

Explosive resistance, as a fraction (negative is a weakness).

***

### falloffRange?

> `readonly` `optional` **falloffRange?**: `number`

Defined in: [src/ships/modules.ts:878](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L878)

Range at which damage starts to drop off, in metres.

***

### fsdHeatRate?

> `readonly` `optional` **fsdHeatRate?**: `number`

Defined in: [src/ships/modules.ts:605](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L605)

Frame shift drive: waste heat generated per second while charging a jump.

#### Remarks

The journal's `FSDHeatRate`, in the same units as
[OutfittingModule.engineHeatRate](../wiki/ships.Interface.OutfittingModule#engineheatrate). It is what Faster Boot Sequence trades
away, what Shielded improves, and the whole of the Deep Charge / Thermal Spread
(`special_fsd_cooled`) experimental effect. A drive's size sets it — every rating
of a size shares one value, and a Supercruise Overcharge (SCO) drive matches the
plain drive of the same size.

***

### fuelCapacity?

> `readonly` `optional` **fuelCapacity?**: `number`

Defined in: [src/ships/modules.ts:658](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L658)

Fuel tank: capacity, in tonnes.

***

### fuelMul?

> `readonly` `optional` **fuelMul?**: `number`

Defined in: [src/ships/modules.ts:591](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L591)

FSD: rating (linear) fuel constant.

***

### fuelPower?

> `readonly` `optional` **fuelPower?**: `number`

Defined in: [src/ships/modules.ts:593](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L593)

FSD: size (power) fuel constant.

***

### guardianZoneResistance?

> `readonly` `optional` **guardianZoneResistance?**: `boolean`

Defined in: [src/ships/modules.ts:708](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L708)

Whether Anti-Guardian Zone Resistance protects this Guardian module from a
Thargoid anti-Guardian field.

#### Remarks

A sparse capability flag rather than a percentage: `true` means the protection is
inherent or the grade-1 blueprint grants it, while absence means it is not granted.
The Guardian Nanite Torpedo Pylons carry it inherently; read engineered
protection from a fitted module's [FittedModule.effectiveStats](../wiki/ships.Interface.FittedModule#effectivestats).

***

### heatEfficiency?

> `readonly` `optional` **heatEfficiency?**: `number`

Defined in: [src/ships/modules.ts:640](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L640)

Power plant: heat efficiency (lower runs cooler).

***

### hullBoost?

> `readonly` `optional` **hullBoost?**: `number`

Defined in: [src/ships/modules.ts:728](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L728)

Armour: the hull hit points this bulkhead adds, as a fraction of the hull's
[Ship.baseArmour](../wiki/ships.Interface.Ship#basearmour) on top of it — `0.8` (lightweight alloy) means
`baseArmour × 1.8`, `2.5` means `baseArmour × 3.5`.

#### Remarks

Carried by the ship-specific armour modules, which are the `core`-category
records with a [OutfittingModule.ship](../wiki/ships.Interface.OutfittingModule#ship). List a hull's options with
[getBulkheadsForShip](../wiki/ships.Function.getBulkheadsForShip).

***

### hullReinforcement?

> `readonly` `optional` **hullReinforcement?**: `number`

Defined in: [src/ships/modules.ts:730](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L730)

Hull reinforcement package: hull hit points added.

***

### integrity?

> `readonly` `optional` **integrity?**: `number`

Defined in: [src/ships/modules.ts:547](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L547)

Integrity (hit points against module damage).

***

### interdictorFacingLimit?

> `readonly` `optional` **interdictorFacingLimit?**: `number`

Defined in: [src/ships/modules.ts:780](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L780)

FSD interdictor: maximum target angle off boresight, in degrees.

***

### interdictorRange?

> `readonly` `optional` **interdictorRange?**: `number`

Defined in: [src/ships/modules.ts:785](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L785)

FSD interdictor: maximum target range, in **seconds to intercept** — the units the
game measures a supercruise separation in, not a distance.

***

### jitter?

> `readonly` `optional` **jitter?**: `number`

Defined in: [src/ships/modules.ts:893](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L893)

Maximum aim deviation, in degrees.

***

### jumpBoost?

> `readonly` `optional` **jumpBoost?**: `number`

Defined in: [src/ships/modules.ts:635](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L635)

Guardian FSD Booster: flat jump-range bonus, in light-years.

***

### kineticResistance?

> `readonly` `optional` **kineticResistance?**: `number`

Defined in: [src/ships/modules.ts:691](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L691)

Kinetic resistance, as a fraction (`0.4` = 40% resisted, `-0.2` = 20% weaker).

***

### mass?

> `readonly` `optional` **mass?**: `number`

Defined in: [src/ships/modules.ts:545](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L545)

Mass, in tonnes.

***

### maxFuel?

> `readonly` `optional` **maxFuel?**: `number`

Defined in: [src/ships/modules.ts:589](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L589)

FSD: maximum fuel per jump, in tonnes.

***

### maximumRange?

> `readonly` `optional` **maximumRange?**: `number`

Defined in: [src/ships/modules.ts:876](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L876)

Maximum effective range, in metres. A weapon does no damage beyond it; on a
non-scanner utility module, it is the effect's reach.

***

### maxMass?

> `readonly` `optional` **maxMass?**: `number`

Defined in: [src/ships/modules.ts:558](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L558)

Maximum mass for the performance curve, in tonnes.

***

### maxMultiplier?

> `readonly` `optional` **maxMultiplier?**: `number`

Defined in: [src/ships/modules.ts:564](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L564)

Maximum performance multiplier, reached at `minMass`.

***

### maxRotationMultiplier?

> `readonly` `optional` **maxRotationMultiplier?**: `number`

Defined in: [src/ships/modules.ts:576](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L576)

Thruster maximum rotation multiplier, reached at `minMass`.

***

### maxSpeedMultiplier?

> `readonly` `optional` **maxSpeedMultiplier?**: `number`

Defined in: [src/ships/modules.ts:570](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L570)

Thruster maximum top-speed multiplier, reached at `minMass`.

***

### minMass?

> `readonly` `optional` **minMass?**: `number`

Defined in: [src/ships/modules.ts:556](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L556)

Minimum mass for the performance curve, in tonnes.

***

### minMultiplier?

> `readonly` `optional` **minMultiplier?**: `number`

Defined in: [src/ships/modules.ts:562](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L562)

Minimum performance multiplier, reached at `maxMass`.

***

### minRotationMultiplier?

> `readonly` `optional` **minRotationMultiplier?**: `number`

Defined in: [src/ships/modules.ts:574](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L574)

Thruster minimum rotation multiplier, reached at `maxMass`.

***

### minSpeedMultiplier?

> `readonly` `optional` **minSpeedMultiplier?**: `number`

Defined in: [src/ships/modules.ts:568](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L568)

Thruster minimum top-speed multiplier, reached at `maxMass`.

***

### moduleProtection?

> `readonly` `optional` **moduleProtection?**: `number`

Defined in: [src/ships/modules.ts:737](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L737)

Module reinforcement package: the fraction of module damage it absorbs
(`0.3` = 30%). Protects the *modules*, not the hull.

***

### optMass?

> `readonly` `optional` **optMass?**: `number`

Defined in: [src/ships/modules.ts:554](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L554)

Optimised mass, in tonnes — thrusters, shield generators, and FSDs.

***

### optMultiplier?

> `readonly` `optional` **optMultiplier?**: `number`

Defined in: [src/ships/modules.ts:560](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L560)

Performance multiplier at `optMass` — thruster speed or shield strength.

***

### optRotationMultiplier?

> `readonly` `optional` **optRotationMultiplier?**: `number`

Defined in: [src/ships/modules.ts:572](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L572)

Thruster rotation multiplier at `optMass`, when distinct from acceleration.

***

### optSpeedMultiplier?

> `readonly` `optional` **optSpeedMultiplier?**: `number`

Defined in: [src/ships/modules.ts:566](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L566)

Thruster top-speed multiplier at `optMass`, when distinct from acceleration.

***

### powerCapacity?

> `readonly` `optional` **powerCapacity?**: `number`

Defined in: [src/ships/modules.ts:638](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L638)

Power plant: power generated, in megawatts.

***

### powerDraw?

> `readonly` `optional` **powerDraw?**: `number`

Defined in: [src/ships/modules.ts:549](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L549)

Power draw, in megawatts.

***

### probeRadius?

> `readonly` `optional` **probeRadius?**: `number`

Defined in: [src/ships/modules.ts:775](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L775)

Detailed Surface Scanner: probe radius, as a **percentage** (`20` = the stock
20%).

#### Remarks

Frontier stores this one as a percentage rather than a fraction, and the journal
reports it that way too — a grade 4 Expanded Probe Scanning Radius roll takes the
stock `20` to `28`. The journal spells the label `DSS_PatchRadius`; the blueprint
recipe spells it `ProbeRadius`, and both resolve here.

***

### projectileRange?

> `readonly` `optional` **projectileRange?**: [`ProjectileRangeBoundaries`](../wiki/ships.Interface.ProjectileRangeBoundaries)

Defined in: [src/ships/modules.ts:880](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L880)

Projectile boundary parameters; these are not effective distances in metres.

***

### rateOfFire?

> `readonly` `optional` **rateOfFire?**: `number`

Defined in: [src/ships/modules.ts:830](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L830)

Shots per second with the burst pattern folded in — the journal's `RateOfFire`.

#### Remarks

Absent on continuous-fire weapons (beam and mining lasers), whose `damage` is
already per second. Excludes charge and reload time; [OutfittingModule.chargeTime](../wiki/ships.Interface.OutfittingModule#chargetime)
is the delay before a shot lands, while [OutfittingModule.clipSize](../wiki/ships.Interface.OutfittingModule#clipsize) and
[OutfittingModule.reloadTime](../wiki/ships.Interface.OutfittingModule#reloadtime) give the sustained rate.

***

### refuelRate?

> `readonly` `optional` **refuelRate?**: `number`

Defined in: [src/ships/modules.ts:656](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L656)

Fuel scoop: scoop rate, in tonnes per second.

***

### reloadTime?

> `readonly` `optional` **reloadTime?**: `number`

Defined in: [src/ships/modules.ts:856](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L856)

Seconds to reload a clip.

***

### roundsPerShot?

> `readonly` `optional` **roundsPerShot?**: `number`

Defined in: [src/ships/modules.ts:820](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L820)

Rounds fired per shot, for the weapons that fire several at once (fragment
cannons, shard cannons). Absent means one round per shot.

***

### scanAngle?

> `readonly` `optional` **scanAngle?**: `number`

Defined in: [src/ships/modules.ts:762](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L762)

Scan cone half-angle, in degrees — how far off boresight a target can sit and
still be scanned. Wide Angle raises it; Long Range and Lightweight narrow it.

***

### scannerRange?

> `readonly` `optional` **scannerRange?**: `number`

Defined in: [src/ships/modules.ts:757](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L757)

Scan range, in **metres**.

#### Remarks

On a **utility scanner** it is the distance the scan reaches. On a **core sensor
suite** it is the range at which a contact with typical emissions resolves — the
"typical sensor range" the outfitting panel shows in kilometres and the journal
reports in metres, not the suite's absolute detection ceiling.

This is the sole distance field on utility scanners and sensor suites. A journal
may spell its modifier `ScannerRange` or `Range`; both labels resolve here. Weapon
distance is the separate [OutfittingModule.maximumRange](../wiki/ships.Interface.OutfittingModule#maximumrange) field.

***

### scanTime?

> `readonly` `optional` **scanTime?**: `number`

Defined in: [src/ships/modules.ts:764](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L764)

Seconds a scan takes to complete. Utility scanners only.

***

### shieldAddition?

> `readonly` `optional` **shieldAddition?**: `number`

Defined in: [src/ships/modules.ts:732](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L732)

Guardian shield reinforcement package: shield megajoules added.

***

### shieldBankDuration?

> `readonly` `optional` **shieldBankDuration?**: `number`

Defined in: [src/ships/modules.ts:682](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L682)

Shield cell bank: seconds one cell keeps reinforcing for.

***

### shieldBankHeat?

> `readonly` `optional` **shieldBankHeat?**: `number`

Defined in: [src/ships/modules.ts:678](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L678)

Shield cell bank: waste heat generated by firing one cell.

***

### shieldBankReinforcement?

> `readonly` `optional` **shieldBankReinforcement?**: `number`

Defined in: [src/ships/modules.ts:676](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L676)

Shield cell bank: shield megajoules restored per second while a cell runs.

***

### shieldBankSpinUp?

> `readonly` `optional` **shieldBankSpinUp?**: `number`

Defined in: [src/ships/modules.ts:680](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L680)

Shield cell bank: seconds between firing a cell and the shields starting to rise.

***

### shieldBoost?

> `readonly` `optional` **shieldBoost?**: `number`

Defined in: [src/ships/modules.ts:669](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L669)

Shield booster: shield strength bonus, as a fraction (`0.04` = +4%).

***

### shieldBrokenRegenRate?

> `readonly` `optional` **shieldBrokenRegenRate?**: `number`

Defined in: [src/ships/modules.ts:667](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L667)

Shield generator: broken (down) regeneration rate, MJ per second.

***

### shieldRegenRate?

> `readonly` `optional` **shieldRegenRate?**: `number`

Defined in: [src/ships/modules.ts:665](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L665)

Shield generator: regeneration rate, MJ per second.

***

### shotSpeed?

> `readonly` `optional` **shotSpeed?**: `number`

Defined in: [src/ships/modules.ts:891](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L891)

Projectile speed, in metres per second.

#### Remarks

Absent on the weapons that have no projectile to speed up — the pulse, burst,
beam and mining lasers, rail guns, Gauss cannons and mine launchers all hit (or
drop) where they are aimed. No registry publishes a figure for them because there
is none, so Long Range and Focused simply leave their shot speed alone; see
[ShipLoadout.applyBlueprint](../wiki/ships.Class.ShipLoadout#applyblueprint).

***

### supercruiseOvercharge?

> `readonly` `optional` **supercruiseOvercharge?**: `boolean`

Defined in: [src/ships/modules.ts:633](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L633)

Frame shift drive: `true` on a Supercruise Overcharge drive, the line the
outfitting screen labels SCO.

#### Remarks

A sparse capability flag on the Overcharge drives and absent everywhere else,
including on the ordinary drives of the same sizes and ratings. Read it rather
than matching `Int_Hyperdrive_Overcharge` on the symbol: the capability is the
record's to state, so a consumer that reads the flag stays correct for any
article the catalogue flags, whatever Frontier names it.

The two lines share every jump constant this library models, so the flag changes
no jump calculation; it is what an outfitting list filters and labels on, and it
is what makes a drive unfittable below its own size — an SCO drive takes the mount
of its own class and no larger one, where an ordinary drive may be underfitted.
The overcharged supercruise behaviour itself — the boosted acceleration and the
extra fuel it burns — is in-flight behaviour the game publishes no figures for,
and the library models none of it.

#### Example

```ts
import { getModuleBySymbol } from '@elite-dangerous-almanac/core/ships/modules';

getModuleBySymbol('Int_Hyperdrive_Overcharge_Size5_Class5')?.supercruiseOvercharge; // -> true
getModuleBySymbol('Int_Hyperdrive_Size5_Class5')?.supercruiseOvercharge; // -> undefined
```

***

### systemsCapacity?

> `readonly` `optional` **systemsCapacity?**: `number`

Defined in: [src/ships/modules.ts:651](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L651)

Power distributor: SYS capacitor capacity.

***

### systemsRecharge?

> `readonly` `optional` **systemsRecharge?**: `number`

Defined in: [src/ships/modules.ts:653](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L653)

Power distributor: maximum SYS recharge at four pips, in megajoules per second.

***

### thermalLoad?

> `readonly` `optional` **thermalLoad?**: `number`

Defined in: [src/ships/modules.ts:866](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L866)

Heat generated — per shot, or per second on a continuous-fire weapon.

***

### thermalResistance?

> `readonly` `optional` **thermalResistance?**: `number`

Defined in: [src/ships/modules.ts:693](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L693)

Thermal resistance, as a fraction (negative is a weakness).

***

### weaponsCapacity?

> `readonly` `optional` **weaponsCapacity?**: `number`

Defined in: [src/ships/modules.ts:643](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L643)

Power distributor: WEP capacitor capacity.

***

### weaponsRecharge?

> `readonly` `optional` **weaponsRecharge?**: `number`

Defined in: [src/ships/modules.ts:645](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L645)

Power distributor: maximum WEP recharge at four pips, in megajoules per second.
