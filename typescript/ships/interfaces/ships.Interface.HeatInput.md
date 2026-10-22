[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / HeatInput

# Interface: HeatInput

Defined in: [src/ships/heat.ts:110](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/heat.ts#L110)

Everything [heatMetrics](../wiki/ships.Function.heatMetrics) needs about a build.

## Properties

### deployedPowerDraw?

> `readonly` `optional` **deployedPowerDraw?**: `number`

Defined in: [src/ships/heat.ts:139](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/heat.ts#L139)

The same with the hardpoints **deployed**, in megawatts. Defaults to
[retractedPowerDraw](#retractedpowerdraw).

***

### deployedThrusterHeatRate?

> `readonly` `optional` **deployedThrusterHeatRate?**: `number`

Defined in: [src/ships/heat.ts:155](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/heat.ts#L155)

The same with the hardpoints **deployed**. Defaults to [thrusterHeatRate](#thrusterheatrate).

#### Remarks

The two differ only on a build whose plant cannot feed everything: deploying the
hardpoints adds the weapons' draw, which can shed the priority group the thrusters
sit in. Thrusters the plant no longer feeds make no heat, so this is `0` there
while [thrusterHeatRate](#thrusterheatrate) is not.

***

### fsdHeatRate?

> `readonly` `optional` **fsdHeatRate?**: `number`

Defined in: [src/ships/heat.ts:160](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/heat.ts#L160)

Waste heat the frame shift drive makes per second while charging a jump
([OutfittingModule.fsdHeatRate](../wiki/ships.Interface.OutfittingModule#fsdheatrate)). Defaults to `0`.

***

### heatCapacity

> `readonly` **heatCapacity**: `number`

Defined in: [src/ships/heat.ts:116](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/heat.ts#L116)

The hull's heat capacity ([Ship.heatCapacity](../wiki/ships.Interface.Ship#heatcapacity)) — its thermal inertia, in
thermal-load units per unit of heat level. It decides how quickly heat moves, and
never where it settles.

***

### heatDissipation

> `readonly` **heatDissipation**: `number`

Defined in: [src/ships/heat.ts:122](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/heat.ts#L122)

The hull's maximum heat dissipation ([Ship.heatDissipation](../wiki/ships.Interface.Ship#heatdissipation)), in
thermal-load units per second — the load the build has to stay under to be safe
indefinitely.

***

### heatEfficiency

> `readonly` **heatEfficiency**: `number`

Defined in: [src/ships/heat.ts:128](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/heat.ts#L128)

The fitted power plant's heat efficiency
([OutfittingModule.heatEfficiency](../wiki/ships.Interface.OutfittingModule#heatefficiency)), post-engineering. Dimensionless, and
lower runs cooler.

***

### retractedPowerDraw?

> `readonly` `optional` **retractedPowerDraw?**: `number`

Defined in: [src/ships/heat.ts:134](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/heat.ts#L134)

Power draw, in megawatts, of the modules the plant actually feeds with the
hardpoints **stowed** — the retracted draw with any unpowered priority group
already dropped. Defaults to `0`.

***

### thrusterHeatRate?

> `readonly` `optional` **thrusterHeatRate?**: `number`

Defined in: [src/ships/heat.ts:145](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/heat.ts#L145)

Waste heat the thrusters make per second at top speed
([OutfittingModule.engineHeatRate](../wiki/ships.Interface.OutfittingModule#engineheatrate)), with the hardpoints stowed. Defaults
to `0`.

***

### weapons?

> `readonly` `optional` **weapons?**: readonly [`HeatWeapon`](../wiki/ships.Interface.HeatWeapon)[]

Defined in: [src/ships/heat.ts:162](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/heat.ts#L162)

Every enabled weapon. Defaults to none.

***

### weaponsCapacity?

> `readonly` `optional` **weaponsCapacity?**: `number`

Defined in: [src/ships/heat.ts:169](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/heat.ts#L169)

The power distributor's weapons-capacitor capacity, in megajoules
([OutfittingModule.weaponsCapacity](../wiki/ships.Interface.OutfittingModule#weaponscapacity)), post-engineering. Defaults to `0`,
which reads as a capacitor that can cover nothing — every weapon then runs at the
drained multiplier in both firing scenarios.
