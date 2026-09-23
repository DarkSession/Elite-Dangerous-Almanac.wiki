[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / BulkheadParams

# Interface: BulkheadParams

Defined in: [src/ships/armour.ts:49](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/ships/armour.ts#L49)

The fitted bulkhead's contribution — read straight off its armour module record.

## Extends

- [`DamageResistanceParams`](../wiki/ships.Interface.DamageResistanceParams)

## Properties

### causticResistance?

> `readonly` `optional` **causticResistance?**: `number`

Defined in: [src/ships/resistances.ts:94](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/ships/resistances.ts#L94)

Caustic resistance, as a fraction (negative is a weakness). Defaults to `0`.

#### Inherited from

[`DamageResistanceParams`](../wiki/ships.Interface.DamageResistanceParams).[`causticResistance`](../wiki/ships.Interface.DamageResistanceParams#causticresistance)

***

### explosiveResistance?

> `readonly` `optional` **explosiveResistance?**: `number`

Defined in: [src/ships/resistances.ts:92](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/ships/resistances.ts#L92)

Explosive resistance, as a fraction (negative is a weakness). Defaults to `0`.

#### Inherited from

[`DamageResistanceParams`](../wiki/ships.Interface.DamageResistanceParams).[`explosiveResistance`](../wiki/ships.Interface.DamageResistanceParams#explosiveresistance)

***

### hullBoost?

> `readonly` `optional` **hullBoost?**: `number`

Defined in: [src/ships/armour.ts:54](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/ships/armour.ts#L54)

Armour bonus as a fraction of the hull's base armour added on top of it: `0.8`
(lightweight alloy) means `baseArmour × 1.8`. Defaults to `0`.

***

### kineticResistance?

> `readonly` `optional` **kineticResistance?**: `number`

Defined in: [src/ships/resistances.ts:88](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/ships/resistances.ts#L88)

Kinetic resistance, as a fraction (negative is a weakness). Defaults to `0`.

#### Inherited from

[`DamageResistanceParams`](../wiki/ships.Interface.DamageResistanceParams).[`kineticResistance`](../wiki/ships.Interface.DamageResistanceParams#kineticresistance)

***

### thermalResistance?

> `readonly` `optional` **thermalResistance?**: `number`

Defined in: [src/ships/resistances.ts:90](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/ships/resistances.ts#L90)

Thermal resistance, as a fraction (negative is a weakness). Defaults to `0`.

#### Inherited from

[`DamageResistanceParams`](../wiki/ships.Interface.DamageResistanceParams).[`thermalResistance`](../wiki/ships.Interface.DamageResistanceParams#thermalresistance)
