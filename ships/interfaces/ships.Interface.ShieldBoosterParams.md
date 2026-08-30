[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ShieldBoosterParams

# Interface: ShieldBoosterParams

Defined in: [src/ships/shields.ts:93](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f5c38728404d47f9ee9d0b99fb6c4ff29af0cb8/typescript/src/ships/shields.ts#L93)

One fitted, powered shield booster's contribution.

## Extends

- [`DamageResistanceParams`](../wiki/ships.Interface.DamageResistanceParams)

## Properties

### causticResistance?

> `readonly` `optional` **causticResistance?**: `number`

Defined in: [src/ships/resistances.ts:94](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f5c38728404d47f9ee9d0b99fb6c4ff29af0cb8/typescript/src/ships/resistances.ts#L94)

Caustic resistance, as a fraction (negative is a weakness). Defaults to `0`.

#### Inherited from

[`DamageResistanceParams`](../wiki/ships.Interface.DamageResistanceParams).[`causticResistance`](../wiki/ships.Interface.DamageResistanceParams#causticresistance)

***

### explosiveResistance?

> `readonly` `optional` **explosiveResistance?**: `number`

Defined in: [src/ships/resistances.ts:92](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f5c38728404d47f9ee9d0b99fb6c4ff29af0cb8/typescript/src/ships/resistances.ts#L92)

Explosive resistance, as a fraction (negative is a weakness). Defaults to `0`.

#### Inherited from

[`DamageResistanceParams`](../wiki/ships.Interface.DamageResistanceParams).[`explosiveResistance`](../wiki/ships.Interface.DamageResistanceParams#explosiveresistance)

***

### kineticResistance?

> `readonly` `optional` **kineticResistance?**: `number`

Defined in: [src/ships/resistances.ts:88](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f5c38728404d47f9ee9d0b99fb6c4ff29af0cb8/typescript/src/ships/resistances.ts#L88)

Kinetic resistance, as a fraction (negative is a weakness). Defaults to `0`.

#### Inherited from

[`DamageResistanceParams`](../wiki/ships.Interface.DamageResistanceParams).[`kineticResistance`](../wiki/ships.Interface.DamageResistanceParams#kineticresistance)

***

### shieldBoost?

> `readonly` `optional` **shieldBoost?**: `number`

Defined in: [src/ships/shields.ts:95](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f5c38728404d47f9ee9d0b99fb6c4ff29af0cb8/typescript/src/ships/shields.ts#L95)

Strength bonus, as a fraction (`0.2` = +20%). Defaults to `0`.

***

### thermalResistance?

> `readonly` `optional` **thermalResistance?**: `number`

Defined in: [src/ships/resistances.ts:90](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f5c38728404d47f9ee9d0b99fb6c4ff29af0cb8/typescript/src/ships/resistances.ts#L90)

Thermal resistance, as a fraction (negative is a weakness). Defaults to `0`.

#### Inherited from

[`DamageResistanceParams`](../wiki/ships.Interface.DamageResistanceParams).[`thermalResistance`](../wiki/ships.Interface.DamageResistanceParams#thermalresistance)
