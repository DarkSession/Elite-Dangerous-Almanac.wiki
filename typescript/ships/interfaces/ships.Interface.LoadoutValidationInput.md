[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / LoadoutValidationInput

# Interface: LoadoutValidationInput

Defined in: [src/ships/loadout-validation.ts:158](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/loadout-validation.ts#L158)

Input to [validateLoadout](../wiki/ships.Function.validateLoadout).

## Properties

### mass?

> `readonly` `optional` **mass?**: [`LoadoutMass`](../wiki/ships.Interface.LoadoutMass)

Defined in: [src/ships/loadout-validation.ts:171](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/loadout-validation.ts#L171)

What the assembled ship weighs, for the one rule that reads a figure: thrusters
rated below the ship's mass cannot move it.

Omit it to check structure alone.

***

### modules

> `readonly` **modules**: readonly [`ValidationModule`](../wiki/ships.Interface.ValidationModule)[]

Defined in: [src/ships/loadout-validation.ts:164](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/loadout-validation.ts#L164)

Fitted modules. Duplicate keys must be retained here so they can be diagnosed.

***

### shipSymbol

> `readonly` **shipSymbol**: `string`

Defined in: [src/ships/loadout-validation.ts:160](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/loadout-validation.ts#L160)

Hull symbol.

***

### slots

> `readonly` **slots**: readonly [`BuildSlot`](../wiki/ships.TypeAlias.BuildSlot)[]

Defined in: [src/ships/loadout-validation.ts:162](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/loadout-validation.ts#L162)

Expanded hull layout.
