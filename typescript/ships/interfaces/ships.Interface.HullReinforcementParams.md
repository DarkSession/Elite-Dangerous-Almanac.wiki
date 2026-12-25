[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / HullReinforcementParams

# Interface: HullReinforcementParams

Defined in: [src/ships/armour.ts:58](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/armour.ts#L58)

One fitted hull reinforcement package (including the Guardian and meta-alloy ones).

## Extends

- [`DamageResistanceParams`](../wiki/ships.Interface.DamageResistanceParams)

## Properties

### causticResistance?

> `readonly` `optional` **causticResistance?**: `number`

Defined in: [src/ships/resistances.ts:94](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/resistances.ts#L94)

Caustic resistance, as a fraction (negative is a weakness). Defaults to `0`.

#### Inherited from

[`DamageResistanceParams`](../wiki/ships.Interface.DamageResistanceParams).[`causticResistance`](../wiki/ships.Interface.DamageResistanceParams#causticresistance)

***

### explosiveResistance?

> `readonly` `optional` **explosiveResistance?**: `number`

Defined in: [src/ships/resistances.ts:92](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/resistances.ts#L92)

Explosive resistance, as a fraction (negative is a weakness). Defaults to `0`.

#### Inherited from

[`DamageResistanceParams`](../wiki/ships.Interface.DamageResistanceParams).[`explosiveResistance`](../wiki/ships.Interface.DamageResistanceParams#explosiveresistance)

***

### hullBoost?

> `readonly` `optional` **hullBoost?**: `number`

Defined in: [src/ships/armour.ts:70](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/armour.ts#L70)

Extra armour as a fraction of the hull's base armour, when the package has been
engineered for it. Defaults to `0`.

#### Remarks

A stock reinforcement package has no hull boost — in game the engineering
modifier *is* the bonus — so this is only non-zero on a build whose journal
carries a `DefenceModifierHealthMultiplier` modifier for the package.

***

### hullReinforcement?

> `readonly` `optional` **hullReinforcement?**: `number`

Defined in: [src/ships/armour.ts:60](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/armour.ts#L60)

Hull hit points added. Defaults to `0`.

***

### kineticResistance?

> `readonly` `optional` **kineticResistance?**: `number`

Defined in: [src/ships/resistances.ts:88](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/resistances.ts#L88)

Kinetic resistance, as a fraction (negative is a weakness). Defaults to `0`.

#### Inherited from

[`DamageResistanceParams`](../wiki/ships.Interface.DamageResistanceParams).[`kineticResistance`](../wiki/ships.Interface.DamageResistanceParams#kineticresistance)

***

### thermalResistance?

> `readonly` `optional` **thermalResistance?**: `number`

Defined in: [src/ships/resistances.ts:90](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/resistances.ts#L90)

Thermal resistance, as a fraction (negative is a weakness). Defaults to `0`.

#### Inherited from

[`DamageResistanceParams`](../wiki/ships.Interface.DamageResistanceParams).[`thermalResistance`](../wiki/ships.Interface.DamageResistanceParams#thermalresistance)
