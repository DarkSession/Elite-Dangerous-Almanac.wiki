[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / OutfittingModule

# Interface: OutfittingModule

Defined in: [src/ships/modules.ts:913](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L913)

One fittable outfitting module: its identity and sparse stats in one flat record.

## Remarks

Keeping the runtime record flat lets engineering modifiers address stat keys directly.
Consumers that need a smaller contract can accept [OutfittingModuleIdentity](../wiki/ships.Interface.OutfittingModuleIdentity),
[OutfittingModuleStats](../wiki/ships.Interface.OutfittingModuleStats), or one of the required groups in
`./module-capabilities`.

## Example

```ts
import { getModuleBySymbol } from '@elite-dangerous-almanac/core/ships/modules';

getModuleBySymbol('Int_Hyperdrive_Size5_Class5')?.engineeringGroup;
// -> 'frameShiftDrives'
```

## Extends

- [`OutfittingModuleIdentity`](../wiki/ships.Interface.OutfittingModuleIdentity)
- [`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats)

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
See [powerDraw](#powerdraw) and `./power`.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`alwaysPowered`](../wiki/ships.Interface.OutfittingModuleStats#alwayspowered)

***

### ammoMaximum?

> `readonly` `optional` **ammoMaximum?**: `number`

Defined in: [src/ships/modules.ts:854](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L854)

Reserve rounds to reload from — the magazine is *not* counted in it, exactly as the
journal's `AmmoInHopper` does not count it. Absent beside a [clipSize](#clipsize) means
nothing limits the refills (the mining Abrasion Blaster); absent beside no clip
either means the module takes no ammunition at all, as the lasers do.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`ammoMaximum`](../wiki/ships.Interface.OutfittingModuleStats#ammomaximum)

***

### armourPiercing?

> `readonly` `optional` **armourPiercing?**: `number`

Defined in: [src/ships/modules.ts:871](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L871)

Armour piercing rating. Damage to a hull is scaled by
`min(1, armourPiercing / hardness)` against a hull of that [Ship.hardness](../wiki/ships.Interface.Ship#hardness).

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`armourPiercing`](../wiki/ships.Interface.OutfittingModuleStats#armourpiercing)

***

### bootTime?

> `readonly` `optional` **bootTime?**: `number`

Defined in: [src/ships/modules.ts:551](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L551)

Boot time from power-on, in seconds.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`bootTime`](../wiki/ships.Interface.OutfittingModuleStats#boottime)

***

### burstInterval?

> `readonly` `optional` **burstInterval?**: `number`

Defined in: [src/ships/modules.ts:832](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L832)

Seconds between shots — between *bursts* on a burst-fire weapon.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`burstInterval`](../wiki/ships.Interface.OutfittingModuleStats#burstinterval)

***

### burstRateOfFire?

> `readonly` `optional` **burstRateOfFire?**: `number`

Defined in: [src/ships/modules.ts:836](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L836)

Shots per second *within* a burst.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`burstRateOfFire`](../wiki/ships.Interface.OutfittingModuleStats#burstrateoffire)

***

### burstRounds?

> `readonly` `optional` **burstRounds?**: `number`

Defined in: [src/ships/modules.ts:834](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L834)

Shots in one burst. Absent (or `1`) on a weapon that does not fire in bursts.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`burstRounds`](../wiki/ships.Interface.OutfittingModuleStats#burstrounds)

***

### cabinCapacity?

> `readonly` `optional` **cabinCapacity?**: `number`

Defined in: [src/ships/modules.ts:662](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L662)

Passenger cabin: capacity, in passenger berths.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`cabinCapacity`](../wiki/ships.Interface.OutfittingModuleStats#cabincapacity)

***

### cargoCapacity?

> `readonly` `optional` **cargoCapacity?**: `number`

Defined in: [src/ships/modules.ts:660](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L660)

Cargo rack: capacity, in tonnes.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`cargoCapacity`](../wiki/ships.Interface.OutfittingModuleStats#cargocapacity)

***

### category

> `readonly` **category**: [`ModuleCategory`](../wiki/ships.TypeAlias.ModuleCategory)

Defined in: [src/ships/modules.ts:286](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L286)

Which kind of slot the module fits.

#### Remarks

Derived from the catalogue the record was read from rather than stored on it —
`CORE_MODULES` is what makes a record `'core'` — so it is always present and
always agrees with the catalogue you found the module in — it is written after
the record's own fields, so the file wins outright. That also makes it the last
key on the record, which is worth knowing only if you serialize one and compare
the resulting string.

#### Inherited from

[`OutfittingModuleIdentity`](../wiki/ships.Interface.OutfittingModuleIdentity).[`category`](../wiki/ships.Interface.OutfittingModuleIdentity#category)

***

### causticResistance?

> `readonly` `optional` **causticResistance?**: `number`

Defined in: [src/ships/modules.ts:697](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L697)

Caustic resistance, as a fraction (negative is a weakness).

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`causticResistance`](../wiki/ships.Interface.OutfittingModuleStats#causticresistance)

***

### chargeTime?

> `readonly` `optional` **chargeTime?**: `number`

Defined in: [src/ships/modules.ts:838](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L838)

Seconds spent charging before a shot (rail guns), if any.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`chargeTime`](../wiki/ships.Interface.OutfittingModuleStats#chargetime)

***

### class

> `readonly` **class**: `number`

Defined in: [src/ships/modules.ts:360](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L360)

The module size, `0`–`8` — the number in the "5A" the outfitting screen shows.

#### Remarks

Frontier calls this the module *class*; it is the slot-size number, not the
grade letter (that is [OutfittingModule.rating](#rating)). Named `class` to match
the source registry.

#### Inherited from

[`OutfittingModuleIdentity`](../wiki/ships.Interface.OutfittingModuleIdentity).[`class`](../wiki/ships.Interface.OutfittingModuleIdentity#class)

***

### clipSize?

> `readonly` `optional` **clipSize?**: `number`

Defined in: [src/ships/modules.ts:847](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L847)

Rounds in a clip before reloading. Absent on weapons that never reload.

#### Remarks

A capacity, and the largest `AmmoInClip` a journal can report for the module.
`ammunitionCapacity` in `./ammunition` reads it together with
[OutfittingModule.ammoMaximum](#ammomaximum).

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`clipSize`](../wiki/ships.Interface.OutfittingModuleStats#clipsize)

***

### cost?

> `readonly` `optional` **cost?**: `number`

Defined in: [src/ships/modules.ts:520](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L520)

Standard purchase price, in credits — the base list price before any station
discount or markup, which is what an outfitting screen quotes at 0% discount.

#### Remarks

Absent on the handful of records no registry prices: the grant-only `*_free`
articles, the Community Goal Corrosion Resistant Cargo Racks, which no station
sells but which are not free, and the 1B shield generator. Treat `undefined` as
"unknown", never as free; see
[`data/ships/SOURCES.md`](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/main/data/ships/SOURCES.md).

#### Inherited from

[`OutfittingModuleIdentity`](../wiki/ships.Interface.OutfittingModuleIdentity).[`cost`](../wiki/ships.Interface.OutfittingModuleIdentity#cost)

***

### damage?

> `readonly` `optional` **damage?**: `number`

Defined in: [src/ships/modules.ts:807](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L807)

Damage per round — or per second on a continuous-fire (beam) weapon.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`damage`](../wiki/ships.Interface.OutfittingModuleStats#damage)

***

### damageComponents?

> `readonly` `optional` **damageComponents?**: [`DamageComponents`](../wiki/ships.Interface.DamageComponents)

Defined in: [src/ships/modules.ts:815](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L815)

Exact damage amounts when in-game verification exposes distinct components.
On effective fitted stats these scale with engineered total damage, and are absent
when engineering converts the weapon to a new fractional damage distribution.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`damageComponents`](../wiki/ships.Interface.OutfittingModuleStats#damagecomponents)

***

### damageDistribution?

> `readonly` `optional` **damageDistribution?**: [`DamageDistribution`](../wiki/ships.Interface.DamageDistribution)

Defined in: [src/ships/modules.ts:809](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L809)

How `damage` splits across the damage types.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`damageDistribution`](../wiki/ships.Interface.OutfittingModuleStats#damagedistribution)

***

### distributorDraw?

> `readonly` `optional` **distributorDraw?**: `number`

Defined in: [src/ships/modules.ts:864](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L864)

Weapons-capacitor draw, in megawatts — per shot, or per second on a
continuous-fire weapon. Shield generators carry it too, as the systems-capacitor
cost of one MJ per second of regeneration — the stat the journal calls
`EnergyPerRegen` rather than `DistributorDraw`, and the one Hi-Cap, Lo-draw and
Force Block move.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`distributorDraw`](../wiki/ships.Interface.OutfittingModuleStats#distributordraw)

***

### engineeringGroup

> `readonly` **engineeringGroup**: [`EngineeringGroupId`](../wiki/ships.TypeAlias.EngineeringGroupId) \| `null`

Defined in: [src/ships/modules.ts:291](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L291)

Stable engineering-menu family, or `null` when the stock module has no ordinary
engineering menu. See [EngineeringGroupId](../wiki/ships.TypeAlias.EngineeringGroupId).

#### Inherited from

[`OutfittingModuleIdentity`](../wiki/ships.Interface.OutfittingModuleIdentity).[`engineeringGroup`](../wiki/ships.Interface.OutfittingModuleIdentity#engineeringgroup)

***

### engineeringLocked?

> `readonly` `optional` **engineeringLocked?**: `boolean`

Defined in: [src/ships/modules.ts:717](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L717)

Whether this particular resolved article accepts no further engineering.

#### Remarks

Stock module catalogues omit this field. `getPreEngineeredStats` sets it on final
pre-engineered Guardian weapons so a fitted article exposes an empty engineering
menu and rejects both blueprints and experimental effects.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`engineeringLocked`](../wiki/ships.Interface.OutfittingModuleStats#engineeringlocked)

***

### engineHeatRate?

> `readonly` `optional` **engineHeatRate?**: `number`

Defined in: [src/ships/modules.ts:586](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L586)

Thrusters: waste heat generated per second at top speed.

#### Remarks

The stat the journal calls `EngineHeatRate` — every Dirty Drive Tuning roll
raises it and every Clean Drive roll lowers it. Frontier's own units: a bare
number the ship's heat model consumes, not a temperature or a percentage.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`engineHeatRate`](../wiki/ships.Interface.OutfittingModuleStats#engineheatrate)

***

### enginesCapacity?

> `readonly` `optional` **enginesCapacity?**: `number`

Defined in: [src/ships/modules.ts:647](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L647)

Power distributor: ENG capacitor capacity.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`enginesCapacity`](../wiki/ships.Interface.OutfittingModuleStats#enginescapacity)

***

### enginesRecharge?

> `readonly` `optional` **enginesRecharge?**: `number`

Defined in: [src/ships/modules.ts:649](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L649)

Power distributor: maximum ENG recharge at four pips, in megajoules per second.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`enginesRecharge`](../wiki/ships.Interface.OutfittingModuleStats#enginesrecharge)

***

### entitlement?

> `readonly` `optional` **entitlement?**: `string`

Defined in: [src/ships/modules.ts:383](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L383)

Frontier's DLC / purchase-grant entitlement token, e.g.
`"ELITE_HORIZONS_V_PLANETARY_LANDINGS"`. Present only on gated modules.

#### Inherited from

[`OutfittingModuleIdentity`](../wiki/ships.Interface.OutfittingModuleIdentity).[`entitlement`](../wiki/ships.Interface.OutfittingModuleIdentity#entitlement)

***

### exclusionGroup?

> `readonly` `optional` **exclusionGroup?**: [`ModuleExclusionGroup`](../wiki/ships.TypeAlias.ModuleExclusionGroup)

Defined in: [src/ships/modules.ts:493](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L493)

One-per-ship family, absent when the module has no exclusive fitting rule.
Two fitted modules sharing this id are structurally invalid.

#### Inherited from

[`OutfittingModuleIdentity`](../wiki/ships.Interface.OutfittingModuleIdentity).[`exclusionGroup`](../wiki/ships.Interface.OutfittingModuleIdentity#exclusiongroup)

***

### explosiveResistance?

> `readonly` `optional` **explosiveResistance?**: `number`

Defined in: [src/ships/modules.ts:695](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L695)

Explosive resistance, as a fraction (negative is a weakness).

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`explosiveResistance`](../wiki/ships.Interface.OutfittingModuleStats#explosiveresistance)

***

### falloffRange?

> `readonly` `optional` **falloffRange?**: `number`

Defined in: [src/ships/modules.ts:878](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L878)

Range at which damage starts to drop off, in metres.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`falloffRange`](../wiki/ships.Interface.OutfittingModuleStats#falloffrange)

***

### familyId

> `readonly` **familyId**: [`OutfittingFamilyId`](../wiki/ships.TypeAlias.OutfittingFamilyId)

Defined in: [src/ships/modules.ts:307](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L307)

Stable outfitting family used to group an outfitting list, such as
`'cargoRacks'`, `'shieldGenerators'` or `'beamLasers'`. See
[OutfittingFamilyId](../wiki/ships.TypeAlias.OutfittingFamilyId).

#### Remarks

Every record carries one, core modules included, so every choice
[ShipLoadout.modulesForSlot](../wiki/ships.Class.ShipLoadout#modulesforslot) returns has a family. Closely related variants
share it: Bi-Weave and Prismatic generators are `'shieldGenerators'`, Mk II and
corrosion-resistant racks are `'cargoRacks'`, and a Powerplay or pre-engineered
variant stays with its base weapon's family.

[OUTFITTING\_FAMILIES](../wiki/ships.Variable.OUTFITTING_FAMILIES) gives the canonical English display name;
`getOutfittingFamilyName` in `i18n/module-families` gives a localized one.

#### Inherited from

[`OutfittingModuleIdentity`](../wiki/ships.Interface.OutfittingModuleIdentity).[`familyId`](../wiki/ships.Interface.OutfittingModuleIdentity#familyid)

***

### fsdHeatRate?

> `readonly` `optional` **fsdHeatRate?**: `number`

Defined in: [src/ships/modules.ts:605](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L605)

Frame shift drive: waste heat generated per second while charging a jump.

#### Remarks

The journal's `FSDHeatRate`, in the same units as
[OutfittingModule.engineHeatRate](#engineheatrate). It is what Faster Boot Sequence trades
away, what Shielded improves, and the whole of the Deep Charge / Thermal Spread
(`special_fsd_cooled`) experimental effect. A drive's size sets it — every rating
of a size shares one value, and a Supercruise Overcharge (SCO) drive matches the
plain drive of the same size.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`fsdHeatRate`](../wiki/ships.Interface.OutfittingModuleStats#fsdheatrate)

***

### fuelCapacity?

> `readonly` `optional` **fuelCapacity?**: `number`

Defined in: [src/ships/modules.ts:658](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L658)

Fuel tank: capacity, in tonnes.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`fuelCapacity`](../wiki/ships.Interface.OutfittingModuleStats#fuelcapacity)

***

### fuelMul?

> `readonly` `optional` **fuelMul?**: `number`

Defined in: [src/ships/modules.ts:591](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L591)

FSD: rating (linear) fuel constant.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`fuelMul`](../wiki/ships.Interface.OutfittingModuleStats#fuelmul)

***

### fuelPower?

> `readonly` `optional` **fuelPower?**: `number`

Defined in: [src/ships/modules.ts:593](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L593)

FSD: size (power) fuel constant.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`fuelPower`](../wiki/ships.Interface.OutfittingModuleStats#fuelpower)

***

### grantOnly?

> `readonly` `optional` **grantOnly?**: `true`

Defined in: [src/ships/modules.ts:403](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L403)

`true` on an article that arrives granted — with a hull or with a bundle — and
that no outfitting screen sells. Absent on every module a station offers.

#### Remarks

They are the starter `*_free` fittings and the bundle-granted Vessel Hangars. Each
is a second identity for an article the game already sells:
`Int_Engine_Size2_Class1_free` is the 2E Thrusters again, which is why
[ShipLoadout.modulesForSlot](../wiki/ships.Class.ShipLoadout#modulesforslot) leaves them out — a picker that offered both
would list "2E Thrusters" twice, once unpriced.

They are still real fitted articles, so they stay in the catalogues and every
lookup resolves one: a build imported from a journal can carry one, and
[getModuleBySymbol](../wiki/ships.Function.getModuleBySymbol) answers for it like any other symbol. Absent is not
`false` — nothing carries `grantOnly: false`.

Do not read it as a price: [OutfittingModule.cost](#cost) is missing on these but
also on articles that are sold and simply unpriced by every registry.

#### Inherited from

[`OutfittingModuleIdentity`](../wiki/ships.Interface.OutfittingModuleIdentity).[`grantOnly`](../wiki/ships.Interface.OutfittingModuleIdentity#grantonly)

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

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`guardianZoneResistance`](../wiki/ships.Interface.OutfittingModuleStats#guardianzoneresistance)

***

### guidance?

> `readonly` `optional` **guidance?**: [`ModuleGuidance`](../wiki/ships.TypeAlias.ModuleGuidance)

Defined in: [src/ships/modules.ts:372](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L372)

A missile/torpedo hardpoint's guidance. Present only on the launchers that
have one; absent on everything else.

#### Inherited from

[`OutfittingModuleIdentity`](../wiki/ships.Interface.OutfittingModuleIdentity).[`guidance`](../wiki/ships.Interface.OutfittingModuleIdentity#guidance)

***

### heatEfficiency?

> `readonly` `optional` **heatEfficiency?**: `number`

Defined in: [src/ships/modules.ts:640](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L640)

Power plant: heat efficiency (lower runs cooler).

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`heatEfficiency`](../wiki/ships.Interface.OutfittingModuleStats#heatefficiency)

***

### hullBoost?

> `readonly` `optional` **hullBoost?**: `number`

Defined in: [src/ships/modules.ts:728](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L728)

Armour: the hull hit points this bulkhead adds, as a fraction of the hull's
[Ship.baseArmour](../wiki/ships.Interface.Ship#basearmour) on top of it — `0.8` (lightweight alloy) means
`baseArmour × 1.8`, `2.5` means `baseArmour × 3.5`.

#### Remarks

Carried by the ship-specific armour modules, which are the `core`-category
records with a [OutfittingModule.ship](#ship). List a hull's options with
[getBulkheadsForShip](../wiki/ships.Function.getBulkheadsForShip).

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`hullBoost`](../wiki/ships.Interface.OutfittingModuleStats#hullboost)

***

### hullReinforcement?

> `readonly` `optional` **hullReinforcement?**: `number`

Defined in: [src/ships/modules.ts:730](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L730)

Hull reinforcement package: hull hit points added.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`hullReinforcement`](../wiki/ships.Interface.OutfittingModuleStats#hullreinforcement)

***

### integrity?

> `readonly` `optional` **integrity?**: `number`

Defined in: [src/ships/modules.ts:547](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L547)

Integrity (hit points against module damage).

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`integrity`](../wiki/ships.Interface.OutfittingModuleStats#integrity)

***

### interdictorFacingLimit?

> `readonly` `optional` **interdictorFacingLimit?**: `number`

Defined in: [src/ships/modules.ts:780](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L780)

FSD interdictor: maximum target angle off boresight, in degrees.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`interdictorFacingLimit`](../wiki/ships.Interface.OutfittingModuleStats#interdictorfacinglimit)

***

### interdictorRange?

> `readonly` `optional` **interdictorRange?**: `number`

Defined in: [src/ships/modules.ts:785](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L785)

FSD interdictor: maximum target range, in **seconds to intercept** — the units the
game measures a supercruise separation in, not a distance.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`interdictorRange`](../wiki/ships.Interface.OutfittingModuleStats#interdictorrange)

***

### jitter?

> `readonly` `optional` **jitter?**: `number`

Defined in: [src/ships/modules.ts:893](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L893)

Maximum aim deviation, in degrees.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`jitter`](../wiki/ships.Interface.OutfittingModuleStats#jitter)

***

### jumpBoost?

> `readonly` `optional` **jumpBoost?**: `number`

Defined in: [src/ships/modules.ts:635](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L635)

Guardian FSD Booster: flat jump-range bonus, in light-years.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`jumpBoost`](../wiki/ships.Interface.OutfittingModuleStats#jumpboost)

***

### kineticResistance?

> `readonly` `optional` **kineticResistance?**: `number`

Defined in: [src/ships/modules.ts:691](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L691)

Kinetic resistance, as a fraction (`0.4` = 40% resisted, `-0.2` = 20% weaker).

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`kineticResistance`](../wiki/ships.Interface.OutfittingModuleStats#kineticresistance)

***

### limitGroup?

> `readonly` `optional` **limitGroup?**: `"experimentalWeapon"`

Defined in: [src/ships/modules.ts:499](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L499)

Per-ship count limit this fitted module consumes, absent when it consumes none.
Read the base allowance and current usage with `calculateModuleLimits` from
`ships/module-limits` rather than inferring the family from a symbol or name.

#### Inherited from

[`OutfittingModuleIdentity`](../wiki/ships.Interface.OutfittingModuleIdentity).[`limitGroup`](../wiki/ships.Interface.OutfittingModuleIdentity#limitgroup)

***

### limitIncrease?

> `readonly` `optional` **limitIncrease?**: [`ModuleLimitIncrease`](../wiki/ships.Interface.ModuleLimitIncrease)

Defined in: [src/ships/modules.ts:508](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L508)

Increase this fitted module grants to a per-ship count allowance.

#### Remarks

The Experimental Weapon Stabiliser grants one additional experimental weapon at
class 3 and two at class 5. The grant comes from the fitted article; module power
state does not change structural fitting validity.

#### Inherited from

[`OutfittingModuleIdentity`](../wiki/ships.Interface.OutfittingModuleIdentity).[`limitIncrease`](../wiki/ships.Interface.OutfittingModuleIdentity#limitincrease)

***

### mass?

> `readonly` `optional` **mass?**: `number`

Defined in: [src/ships/modules.ts:545](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L545)

Mass, in tonnes.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`mass`](../wiki/ships.Interface.OutfittingModuleStats#mass)

***

### maxFuel?

> `readonly` `optional` **maxFuel?**: `number`

Defined in: [src/ships/modules.ts:589](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L589)

FSD: maximum fuel per jump, in tonnes.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`maxFuel`](../wiki/ships.Interface.OutfittingModuleStats#maxfuel)

***

### maximumRange?

> `readonly` `optional` **maximumRange?**: `number`

Defined in: [src/ships/modules.ts:876](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L876)

Maximum effective range, in metres. A weapon does no damage beyond it; on a
non-scanner utility module, it is the effect's reach.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`maximumRange`](../wiki/ships.Interface.OutfittingModuleStats#maximumrange)

***

### maxMass?

> `readonly` `optional` **maxMass?**: `number`

Defined in: [src/ships/modules.ts:558](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L558)

Maximum mass for the performance curve, in tonnes.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`maxMass`](../wiki/ships.Interface.OutfittingModuleStats#maxmass)

***

### maxMultiplier?

> `readonly` `optional` **maxMultiplier?**: `number`

Defined in: [src/ships/modules.ts:564](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L564)

Maximum performance multiplier, reached at `minMass`.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`maxMultiplier`](../wiki/ships.Interface.OutfittingModuleStats#maxmultiplier)

***

### maxRotationMultiplier?

> `readonly` `optional` **maxRotationMultiplier?**: `number`

Defined in: [src/ships/modules.ts:576](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L576)

Thruster maximum rotation multiplier, reached at `minMass`.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`maxRotationMultiplier`](../wiki/ships.Interface.OutfittingModuleStats#maxrotationmultiplier)

***

### maxSpeedMultiplier?

> `readonly` `optional` **maxSpeedMultiplier?**: `number`

Defined in: [src/ships/modules.ts:570](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L570)

Thruster maximum top-speed multiplier, reached at `minMass`.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`maxSpeedMultiplier`](../wiki/ships.Interface.OutfittingModuleStats#maxspeedmultiplier)

***

### minMass?

> `readonly` `optional` **minMass?**: `number`

Defined in: [src/ships/modules.ts:556](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L556)

Minimum mass for the performance curve, in tonnes.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`minMass`](../wiki/ships.Interface.OutfittingModuleStats#minmass)

***

### minMultiplier?

> `readonly` `optional` **minMultiplier?**: `number`

Defined in: [src/ships/modules.ts:562](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L562)

Minimum performance multiplier, reached at `maxMass`.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`minMultiplier`](../wiki/ships.Interface.OutfittingModuleStats#minmultiplier)

***

### minRotationMultiplier?

> `readonly` `optional` **minRotationMultiplier?**: `number`

Defined in: [src/ships/modules.ts:574](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L574)

Thruster minimum rotation multiplier, reached at `maxMass`.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`minRotationMultiplier`](../wiki/ships.Interface.OutfittingModuleStats#minrotationmultiplier)

***

### minSpeedMultiplier?

> `readonly` `optional` **minSpeedMultiplier?**: `number`

Defined in: [src/ships/modules.ts:568](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L568)

Thruster minimum top-speed multiplier, reached at `maxMass`.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`minSpeedMultiplier`](../wiki/ships.Interface.OutfittingModuleStats#minspeedmultiplier)

***

### moduleProtection?

> `readonly` `optional` **moduleProtection?**: `number`

Defined in: [src/ships/modules.ts:737](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L737)

Module reinforcement package: the fraction of module damage it absorbs
(`0.3` = 30%). Protects the *modules*, not the hull.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`moduleProtection`](../wiki/ships.Interface.OutfittingModuleStats#moduleprotection)

***

### mount?

> `readonly` `optional` **mount?**: [`ModuleMount`](../wiki/ships.TypeAlias.ModuleMount)

Defined in: [src/ships/modules.ts:367](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L367)

How the weapon is aimed. Present only on hardpoint weapons that have a mount
variant; absent on every other module.

#### Inherited from

[`OutfittingModuleIdentity`](../wiki/ships.Interface.OutfittingModuleIdentity).[`mount`](../wiki/ships.Interface.OutfittingModuleIdentity#mount)

***

### name

> `readonly` **name**: `string`

Defined in: [src/ships/modules.ts:351](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L351)

Stable, descriptive English name, e.g. `"Pulse Laser"`.

#### Remarks

This is a canonical library label, not a byte-exact copy of the game's
localized UI text: abbreviations such as FSD and AFM are expanded for readability.
It is not localized and is not suitable as a localization key.

**Not unique** — the game shows most modules at several sizes and ratings, and
every hull's armour shares the same five names. Use [OutfittingModule.symbol](#symbol)
as the key; [getModulesByName](../wiki/ships.Function.getModulesByName) returns every match.

#### Inherited from

[`OutfittingModuleIdentity`](../wiki/ships.Interface.OutfittingModuleIdentity).[`name`](../wiki/ships.Interface.OutfittingModuleIdentity#name)

***

### optMass?

> `readonly` `optional` **optMass?**: `number`

Defined in: [src/ships/modules.ts:554](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L554)

Optimised mass, in tonnes — thrusters, shield generators, and FSDs.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`optMass`](../wiki/ships.Interface.OutfittingModuleStats#optmass)

***

### optMultiplier?

> `readonly` `optional` **optMultiplier?**: `number`

Defined in: [src/ships/modules.ts:560](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L560)

Performance multiplier at `optMass` — thruster speed or shield strength.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`optMultiplier`](../wiki/ships.Interface.OutfittingModuleStats#optmultiplier)

***

### optRotationMultiplier?

> `readonly` `optional` **optRotationMultiplier?**: `number`

Defined in: [src/ships/modules.ts:572](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L572)

Thruster rotation multiplier at `optMass`, when distinct from acceleration.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`optRotationMultiplier`](../wiki/ships.Interface.OutfittingModuleStats#optrotationmultiplier)

***

### optSpeedMultiplier?

> `readonly` `optional` **optSpeedMultiplier?**: `number`

Defined in: [src/ships/modules.ts:566](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L566)

Thruster top-speed multiplier at `optMass`, when distinct from acceleration.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`optSpeedMultiplier`](../wiki/ships.Interface.OutfittingModuleStats#optspeedmultiplier)

***

### powerCapacity?

> `readonly` `optional` **powerCapacity?**: `number`

Defined in: [src/ships/modules.ts:638](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L638)

Power plant: power generated, in megawatts.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`powerCapacity`](../wiki/ships.Interface.OutfittingModuleStats#powercapacity)

***

### powerDraw?

> `readonly` `optional` **powerDraw?**: `number`

Defined in: [src/ships/modules.ts:549](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L549)

Power draw, in megawatts.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`powerDraw`](../wiki/ships.Interface.OutfittingModuleStats#powerdraw)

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

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`probeRadius`](../wiki/ships.Interface.OutfittingModuleStats#proberadius)

***

### projectileRange?

> `readonly` `optional` **projectileRange?**: [`ProjectileRangeBoundaries`](../wiki/ships.Interface.ProjectileRangeBoundaries)

Defined in: [src/ships/modules.ts:880](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L880)

Projectile boundary parameters; these are not effective distances in metres.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`projectileRange`](../wiki/ships.Interface.OutfittingModuleStats#projectilerange)

***

### rateOfFire?

> `readonly` `optional` **rateOfFire?**: `number`

Defined in: [src/ships/modules.ts:830](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L830)

Shots per second with the burst pattern folded in — the journal's `RateOfFire`.

#### Remarks

Absent on continuous-fire weapons (beam and mining lasers), whose `damage` is
already per second. Excludes charge and reload time; [OutfittingModule.chargeTime](#chargetime)
is the delay before a shot lands, while [OutfittingModule.clipSize](#clipsize) and
[OutfittingModule.reloadTime](#reloadtime) give the sustained rate.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`rateOfFire`](../wiki/ships.Interface.OutfittingModuleStats#rateoffire)

***

### rating

> `readonly` **rating**: [`ModuleRating`](../wiki/ships.TypeAlias.ModuleRating)

Defined in: [src/ships/modules.ts:362](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L362)

The grade letter, `A`–`I` — the letter in the "5A" the screen shows.

#### Inherited from

[`OutfittingModuleIdentity`](../wiki/ships.Interface.OutfittingModuleIdentity).[`rating`](../wiki/ships.Interface.OutfittingModuleIdentity#rating)

***

### refuelRate?

> `readonly` `optional` **refuelRate?**: `number`

Defined in: [src/ships/modules.ts:656](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L656)

Fuel scoop: scoop rate, in tonnes per second.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`refuelRate`](../wiki/ships.Interface.OutfittingModuleStats#refuelrate)

***

### reloadTime?

> `readonly` `optional` **reloadTime?**: `number`

Defined in: [src/ships/modules.ts:856](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L856)

Seconds to reload a clip.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`reloadTime`](../wiki/ships.Interface.OutfittingModuleStats#reloadtime)

***

### restrictedToShips?

> `readonly` `optional` **restrictedToShips?**: readonly `string`[]

Defined in: [src/ships/modules.ts:435](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L435)

The hull symbol(s) a module is restricted to, when it is ship-specific — e.g.
`["Explorer_NX"]` for the Caspian Explorer's MkII Gravity Optimised thrusters.

#### Remarks

Present only on the handful of non-armour modules limited to particular hulls.
Armour is ship-specific too, but that restriction lives in
[OutfittingModule.ship](#ship) / [getBulkheadsForShip](../wiki/ships.Function.getBulkheadsForShip), not here. Symbols
match [Ship.symbol](../wiki/ships.Interface.Ship#symbol).

#### Inherited from

[`OutfittingModuleIdentity`](../wiki/ships.Interface.OutfittingModuleIdentity).[`restrictedToShips`](../wiki/ships.Interface.OutfittingModuleIdentity#restrictedtoships)

***

### restrictedToSlot?

> `readonly` `optional` **restrictedToSlot?**: [`SlotRestriction`](../wiki/ships.TypeAlias.SlotRestriction)

Defined in: [src/ships/modules.ts:488](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L488)

The slot restriction a module **requires** — it fits only mounts carrying this
[SlotRestriction](../wiki/ships.TypeAlias.SlotRestriction), either as their `restriction` or as their `alsoTakes`,
and no other mount.

#### Remarks

Not to be confused with [OutfittingModule.slot](#slot), which names *one* mount
the module fills; this narrows a whole family of them, and the two never appear
on the same record.

The mirror image of `BuildSlot.restriction`, and the other half of the same
rule: a mount's restriction says which modules it takes, this says which mounts
a module goes in. Most restricted families bind one way only — a cargo rack fits
a `cargo` mount *and* any unrestricted optional — so this is present on just the
records the game sells for one kind of mount and nowhere else:

| Module | Requires |
| --- | --- |
| `Int_PlanetApproachSuite`, `Int_PlanetApproachSuite_Advanced` | `planetaryApproachSuite` |
| `Int_LargeCargoRack_Size5_Class1` – `Int_LargeCargoRack_Size8_class1` (Mk II Cargo Rack) | `cargo` |
| `Int_MultiDroneControl_MiningV2_Size5_Class5` (Mk II Mining Multi-Limpet Controller) | `limpetController` |
| `Hpt_MiningToolV2_Fixed_Large` (Mining Volley Repeater) | `mining` |

The Mining Volley Repeater fits the Type-11 Prospector's large mining mount
(`LargeMiningHardpoint1`) and the two Anaconda Mk II hardpoints whose `alsoTakes`
is `'mining'`, which take every weapon too. In the same way, the Mk II Cargo Racks
fit the Copperhead's `Slot02_Size6` and `Slot03_Size5`, whose `alsoTakes` is
`'cargo'`, which take every ordinary optional module too.

It composes with [OutfittingModule.restrictedToShips](#restrictedtoships) rather than replacing
it: the Mk II racks name both the hulls that can buy them and the kind of mount they
go in, and a build must satisfy both. Where a module names a hull and nothing else
— the Mk II Vessel Hangars, say — it fits that hull's ordinary optionals like
anything else. As with [OutfittingModule.slot](#slot), the rule is read off the
record rather than the symbol.

#### Example

```ts
import { getModuleBySymbol } from '@elite-dangerous-almanac/core/ships/modules';
import { INTERNAL_MODULES } from '@elite-dangerous-almanac/core/ships/modules-internal';
import { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

const rack = getModuleBySymbol('Int_LargeCargoRack_Size8_class1', INTERNAL_MODULES)!;
rack.restrictedToSlot; // -> 'cargo'
ShipLoadout.empty('PantherMkII').setModule('Cargo01', rack); // fits
try {
    ShipLoadout.empty('PantherMkII').setModule('Slot01_Size8', rack);
} catch (error) {
    if (error instanceof TypeError) error.message;
    // -> 'ShipLoadout.setModule: Int_LargeCargoRack_Size8_class1 → Slot01_Size8: module only fits a mount that takes cargo racks and fuel tanks'
}
```

#### Inherited from

[`OutfittingModuleIdentity`](../wiki/ships.Interface.OutfittingModuleIdentity).[`restrictedToSlot`](../wiki/ships.Interface.OutfittingModuleIdentity#restrictedtoslot)

***

### roundsPerShot?

> `readonly` `optional` **roundsPerShot?**: `number`

Defined in: [src/ships/modules.ts:820](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L820)

Rounds fired per shot, for the weapons that fire several at once (fragment
cannons, shard cannons). Absent means one round per shot.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`roundsPerShot`](../wiki/ships.Interface.OutfittingModuleStats#roundspershot)

***

### scanAngle?

> `readonly` `optional` **scanAngle?**: `number`

Defined in: [src/ships/modules.ts:762](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L762)

Scan cone half-angle, in degrees — how far off boresight a target can sit and
still be scanned. Wide Angle raises it; Long Range and Lightweight narrow it.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`scanAngle`](../wiki/ships.Interface.OutfittingModuleStats#scanangle)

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
distance is the separate [OutfittingModule.maximumRange](#maximumrange) field.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`scannerRange`](../wiki/ships.Interface.OutfittingModuleStats#scannerrange)

***

### scanTime?

> `readonly` `optional` **scanTime?**: `number`

Defined in: [src/ships/modules.ts:764](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L764)

Seconds a scan takes to complete. Utility scanners only.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`scanTime`](../wiki/ships.Interface.OutfittingModuleStats#scantime)

***

### shieldAddition?

> `readonly` `optional` **shieldAddition?**: `number`

Defined in: [src/ships/modules.ts:732](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L732)

Guardian shield reinforcement package: shield megajoules added.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`shieldAddition`](../wiki/ships.Interface.OutfittingModuleStats#shieldaddition)

***

### shieldBankDuration?

> `readonly` `optional` **shieldBankDuration?**: `number`

Defined in: [src/ships/modules.ts:682](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L682)

Shield cell bank: seconds one cell keeps reinforcing for.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`shieldBankDuration`](../wiki/ships.Interface.OutfittingModuleStats#shieldbankduration)

***

### shieldBankHeat?

> `readonly` `optional` **shieldBankHeat?**: `number`

Defined in: [src/ships/modules.ts:678](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L678)

Shield cell bank: waste heat generated by firing one cell.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`shieldBankHeat`](../wiki/ships.Interface.OutfittingModuleStats#shieldbankheat)

***

### shieldBankReinforcement?

> `readonly` `optional` **shieldBankReinforcement?**: `number`

Defined in: [src/ships/modules.ts:676](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L676)

Shield cell bank: shield megajoules restored per second while a cell runs.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`shieldBankReinforcement`](../wiki/ships.Interface.OutfittingModuleStats#shieldbankreinforcement)

***

### shieldBankSpinUp?

> `readonly` `optional` **shieldBankSpinUp?**: `number`

Defined in: [src/ships/modules.ts:680](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L680)

Shield cell bank: seconds between firing a cell and the shields starting to rise.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`shieldBankSpinUp`](../wiki/ships.Interface.OutfittingModuleStats#shieldbankspinup)

***

### shieldBoost?

> `readonly` `optional` **shieldBoost?**: `number`

Defined in: [src/ships/modules.ts:669](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L669)

Shield booster: shield strength bonus, as a fraction (`0.04` = +4%).

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`shieldBoost`](../wiki/ships.Interface.OutfittingModuleStats#shieldboost)

***

### shieldBrokenRegenRate?

> `readonly` `optional` **shieldBrokenRegenRate?**: `number`

Defined in: [src/ships/modules.ts:667](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L667)

Shield generator: broken (down) regeneration rate, MJ per second.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`shieldBrokenRegenRate`](../wiki/ships.Interface.OutfittingModuleStats#shieldbrokenregenrate)

***

### shieldRegenRate?

> `readonly` `optional` **shieldRegenRate?**: `number`

Defined in: [src/ships/modules.ts:665](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L665)

Shield generator: regeneration rate, MJ per second.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`shieldRegenRate`](../wiki/ships.Interface.OutfittingModuleStats#shieldregenrate)

***

### ship?

> `readonly` `optional` **ship?**: `string`

Defined in: [src/ships/modules.ts:378](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L378)

The hull an armour variant belongs to, e.g. `"Anaconda"`. Present only on the
`core`-category armour modules, which are the one ship-specific module;
absent on every generic module.

#### Inherited from

[`OutfittingModuleIdentity`](../wiki/ships.Interface.OutfittingModuleIdentity).[`ship`](../wiki/ships.Interface.OutfittingModuleIdentity#ship)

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

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`shotSpeed`](../wiki/ships.Interface.OutfittingModuleStats#shotspeed)

***

### slot?

> `readonly` `optional` **slot?**: [`ModuleSlot`](../wiki/ships.TypeAlias.ModuleSlot)

Defined in: [src/ships/modules.ts:338](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L338)

The one fixed mount this module fills, when it fills one: `'armour'` or one of
the seven [CoreSlotType](../wiki/ships.TypeAlias.CoreSlotType) core functions.

#### Remarks

Present on every `core` module, and on the Guardian Hybrid power plants
and power distributors — which Frontier files under `internal`, but which go in
a core mount. Absent on everything else, because there is no one mount to name:
a weapon, a utility fitting or an ordinary optional internal fits any mount of
its kind that is large enough.

This is the module's half of the fit rule and `BuildSlot.core` is the mount's
half; `ShipLoadout.setModule` matches the two. **The rule is read off the record,
not off the symbol**: `Int_Engine_*` being thrusters is a naming habit the Python
Mk II's `Int_MkIIAgileBoost_*` already breaks, and a record you assembled yourself
without a `slot` will not go into a core mount at all. Resolve records from a
catalogue ([getModuleBySymbol](../wiki/ships.Function.getModuleBySymbol)) and the question does not arise.

A `fuelTank` is the one module that fits somewhere else as well: its own core
mount *and* any optional slot large enough.

#### Example

```ts
import { getModuleBySymbol } from '@elite-dangerous-almanac/core/ships/modules';

getModuleBySymbol('Int_Hyperdrive_Size5_Class5')?.slot; // -> 'frameShiftDrive'
getModuleBySymbol('Anaconda_Armour_Grade1')?.slot;      // -> 'armour'
getModuleBySymbol('Int_CargoRack_Size4_Class1')?.slot;  // -> undefined
```

#### Inherited from

[`OutfittingModuleIdentity`](../wiki/ships.Interface.OutfittingModuleIdentity).[`slot`](../wiki/ships.Interface.OutfittingModuleIdentity#slot)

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

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`supercruiseOvercharge`](../wiki/ships.Interface.OutfittingModuleStats#supercruiseovercharge)

***

### symbol

> `readonly` **symbol**: `string`

Defined in: [src/ships/modules.ts:274](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L274)

Internal identifier, e.g. `"Hpt_PulseLaser_Fixed_Small"`. Unique — the module's key.

#### Inherited from

[`OutfittingModuleIdentity`](../wiki/ships.Interface.OutfittingModuleIdentity).[`symbol`](../wiki/ships.Interface.OutfittingModuleIdentity#symbol)

***

### systemsCapacity?

> `readonly` `optional` **systemsCapacity?**: `number`

Defined in: [src/ships/modules.ts:651](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L651)

Power distributor: SYS capacitor capacity.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`systemsCapacity`](../wiki/ships.Interface.OutfittingModuleStats#systemscapacity)

***

### systemsRecharge?

> `readonly` `optional` **systemsRecharge?**: `number`

Defined in: [src/ships/modules.ts:653](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L653)

Power distributor: maximum SYS recharge at four pips, in megajoules per second.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`systemsRecharge`](../wiki/ships.Interface.OutfittingModuleStats#systemsrecharge)

***

### thermalLoad?

> `readonly` `optional` **thermalLoad?**: `number`

Defined in: [src/ships/modules.ts:866](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L866)

Heat generated — per shot, or per second on a continuous-fire weapon.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`thermalLoad`](../wiki/ships.Interface.OutfittingModuleStats#thermalload)

***

### thermalResistance?

> `readonly` `optional` **thermalResistance?**: `number`

Defined in: [src/ships/modules.ts:693](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L693)

Thermal resistance, as a fraction (negative is a weakness).

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`thermalResistance`](../wiki/ships.Interface.OutfittingModuleStats#thermalresistance)

***

### unfittable?

> `readonly` `optional` **unfittable?**: `true`

Defined in: [src/ships/modules.ts:423](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L423)

`true` when the game fits this module to no mount.

#### Remarks

The Kill Warrant Scanners carry it: the game removed their mount eligibility, so
no ship can fit one. The records stay in the catalogues, so a build captured
before that change still resolves every symbol. A loadout import removes the
module and reports it as `unfittable` in `ShipLoadout.importOutcomes`.
`ShipLoadout.setModule` refuses it with the `unfittable` constraint, and
`ShipLoadout.modulesForSlot` does not list it. Absent is not `false`.

#### Example

```ts
import { getModuleBySymbol } from '@elite-dangerous-almanac/core/ships/modules';
import { UTILITY_MODULES } from '@elite-dangerous-almanac/core/ships/modules-utility';

getModuleBySymbol('Hpt_CrimeScanner_Size0_Class5', UTILITY_MODULES)?.unfittable; // -> true
```

#### Inherited from

[`OutfittingModuleIdentity`](../wiki/ships.Interface.OutfittingModuleIdentity).[`unfittable`](../wiki/ships.Interface.OutfittingModuleIdentity#unfittable)

***

### weaponsCapacity?

> `readonly` `optional` **weaponsCapacity?**: `number`

Defined in: [src/ships/modules.ts:643](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L643)

Power distributor: WEP capacitor capacity.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`weaponsCapacity`](../wiki/ships.Interface.OutfittingModuleStats#weaponscapacity)

***

### weaponsRecharge?

> `readonly` `optional` **weaponsRecharge?**: `number`

Defined in: [src/ships/modules.ts:645](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L645)

Power distributor: maximum WEP recharge at four pips, in megajoules per second.

#### Inherited from

[`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats).[`weaponsRecharge`](../wiki/ships.Interface.OutfittingModuleStats#weaponsrecharge)
