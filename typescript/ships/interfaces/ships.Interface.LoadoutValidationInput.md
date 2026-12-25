[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / LoadoutValidationInput

# Interface: LoadoutValidationInput

Defined in: [src/ships/loadout-validation.ts:157](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/loadout-validation.ts#L157)

Input to [validateLoadout](../wiki/ships.Function.validateLoadout).

## Properties

### mass?

> `readonly` `optional` **mass?**: [`LoadoutMass`](../wiki/ships.Interface.LoadoutMass)

Defined in: [src/ships/loadout-validation.ts:170](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/loadout-validation.ts#L170)

What the assembled ship weighs, for the one rule that reads a figure: thrusters
rated below the ship's mass cannot move it.

Omit it to check structure alone.

***

### modules

> `readonly` **modules**: readonly [`ValidationModule`](../wiki/ships.Interface.ValidationModule)[]

Defined in: [src/ships/loadout-validation.ts:163](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/loadout-validation.ts#L163)

Fitted modules. Duplicate keys must be retained here so they can be diagnosed.

***

### shipSymbol

> `readonly` **shipSymbol**: `string`

Defined in: [src/ships/loadout-validation.ts:159](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/loadout-validation.ts#L159)

Hull symbol.

***

### slots

> `readonly` **slots**: readonly [`BuildSlot`](../wiki/ships.TypeAlias.BuildSlot)[]

Defined in: [src/ships/loadout-validation.ts:161](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/loadout-validation.ts#L161)

Expanded hull layout.
