[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / LoadoutValidationInput

# Interface: LoadoutValidationInput

Defined in: [src/ships/loadout-validation.ts:155](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/loadout-validation.ts#L155)

Input to [validateLoadout](../wiki/ships.Function.validateLoadout).

## Properties

### mass?

> `readonly` `optional` **mass?**: [`LoadoutMass`](../wiki/ships.Interface.LoadoutMass)

Defined in: [src/ships/loadout-validation.ts:168](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/loadout-validation.ts#L168)

What the assembled ship weighs, for the one rule that reads a figure: thrusters
rated below the ship's mass cannot move it.

Omit it to check structure alone.

***

### modules

> `readonly` **modules**: readonly [`ValidationModule`](../wiki/ships.Interface.ValidationModule)[]

Defined in: [src/ships/loadout-validation.ts:161](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/loadout-validation.ts#L161)

Fitted modules. Duplicate keys must be retained here so they can be diagnosed.

***

### shipSymbol

> `readonly` **shipSymbol**: `string`

Defined in: [src/ships/loadout-validation.ts:157](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/loadout-validation.ts#L157)

Hull symbol.

***

### slots

> `readonly` **slots**: readonly [`BuildSlot`](../wiki/ships.TypeAlias.BuildSlot)[]

Defined in: [src/ships/loadout-validation.ts:159](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/loadout-validation.ts#L159)

Expanded hull layout.
