[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / LoadoutMass

# Interface: LoadoutMass

Defined in: [src/ships/loadout-validation.ts:176](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/ed4ad9cf47e49e1393ceb934579e04c2e43fa702/typescript/src/ships/loadout-validation.ts#L176)

What a build weighs at each load a thruster rating is read against, in tonnes.

## Remarks

State as much as the build knows. [fuel](#fuel) and [cargo](#cargo) are *capacities*,
not a chosen load: the rule weighs a full tank and a full hold, because those are the
heaviest the build can become without being re-fitted. Leave one off and the loads
above it simply go unchecked.

## Properties

### cargo?

> `readonly` `optional` **cargo?**: `number`

Defined in: [src/ships/loadout-validation.ts:190](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/ed4ad9cf47e49e1393ceb934579e04c2e43fa702/typescript/src/ships/loadout-validation.ts#L190)

Cargo capacity, as fitted racks allow rather than as any hold currently holds.

***

### dry

> `readonly` **dry**: `number`

Defined in: [src/ships/loadout-validation.ts:186](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/ed4ad9cf47e49e1393ceb934579e04c2e43fa702/typescript/src/ships/loadout-validation.ts#L186)

Hull plus every fitted module, an empty tank and no cargo — a build's
[unladenMass](../wiki/ships.Class.ShipLoadout#unladenmass).

#### Remarks

Despite that name this is the *dry* figure: a journal's `UnladenMass` excludes
fuel, while the game's own "unladen mass" readout includes a full tank. The two
are told apart here as [ThrusterLoad](../wiki/ships.TypeAlias.ThrusterLoad)'s `dry` and `unladen`.

***

### fuel?

> `readonly` `optional` **fuel?**: `number`

Defined in: [src/ships/loadout-validation.ts:188](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/ed4ad9cf47e49e1393ceb934579e04c2e43fa702/typescript/src/ships/loadout-validation.ts#L188)

Main-tank capacity. The reserve is not counted, as the flight model does not.
