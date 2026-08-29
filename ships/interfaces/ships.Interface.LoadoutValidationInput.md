[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / LoadoutValidationInput

# Interface: LoadoutValidationInput

Defined in: [src/ships/loadout-validation.ts:151](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/loadout-validation.ts#L151)

Input to [validateLoadout](../wiki/ships.Function.validateLoadout).

## Properties

### mass?

> `readonly` `optional` **mass?**: [`LoadoutMass`](../wiki/ships.Interface.LoadoutMass)

Defined in: [src/ships/loadout-validation.ts:164](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/loadout-validation.ts#L164)

What the assembled ship weighs, for the one rule that reads a figure: thrusters
rated below the ship's mass cannot move it.

Omit it to check structure alone.

***

### modules

> `readonly` **modules**: readonly [`ValidationModule`](../wiki/ships.Interface.ValidationModule)[]

Defined in: [src/ships/loadout-validation.ts:157](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/loadout-validation.ts#L157)

Fitted modules. Duplicate keys must be retained here so they can be diagnosed.

***

### shipSymbol

> `readonly` **shipSymbol**: `string`

Defined in: [src/ships/loadout-validation.ts:153](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/loadout-validation.ts#L153)

Hull symbol.

***

### slots

> `readonly` **slots**: readonly [`BuildSlot`](../wiki/ships.TypeAlias.BuildSlot)[]

Defined in: [src/ships/loadout-validation.ts:155](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/loadout-validation.ts#L155)

Expanded hull layout.
