[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / SuitLoadoutEvent

# Interface: SuitLoadoutEvent

Defined in: [src/equipment/suit-loadout.ts:80](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/equipment/suit-loadout.ts#L80)

A journal `SuitLoadout`, `SwitchSuitLoadout` or `CreateSuitLoadout` event.

## Remarks

`event` and `timestamp` name the journal line rather than the loadout, and the
`_Localised` fields are the game's own display text for a locale. [parseSuitLoadout](../wiki/equipment.Function.parseSuitLoadout) drops all four; `i18n/suits`, `i18n/personal-weapons` and
`i18n/personal-modifications` answer for display text in every stored locale.

## Properties

### event?

> `readonly` `optional` **event?**: `string`

Defined in: [src/equipment/suit-loadout.ts:82](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/equipment/suit-loadout.ts#L82)

The journal event name. Accepted on input, and not part of the loadout.

***

### LoadoutID?

> `readonly` `optional` **LoadoutID?**: `number`

Defined in: [src/equipment/suit-loadout.ts:94](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/equipment/suit-loadout.ts#L94)

The saved loadout's id.

***

### LoadoutName?

> `readonly` `optional` **LoadoutName?**: `string`

Defined in: [src/equipment/suit-loadout.ts:96](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/equipment/suit-loadout.ts#L96)

The player-given loadout name, e.g. `"Double Trouble"`.

***

### Modules?

> `readonly` `optional` **Modules?**: readonly [`SuitLoadoutModuleEvent`](../wiki/equipment.Interface.SuitLoadoutModuleEvent)[]

Defined in: [src/equipment/suit-loadout.ts:98](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/equipment/suit-loadout.ts#L98)

The weapon at each occupied mount.

***

### SuitID?

> `readonly` `optional` **SuitID?**: `number`

Defined in: [src/equipment/suit-loadout.ts:86](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/equipment/suit-loadout.ts#L86)

The owned suit instance's id.

***

### SuitMods?

> `readonly` `optional` **SuitMods?**: readonly `string`[]

Defined in: [src/equipment/suit-loadout.ts:92](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/equipment/suit-loadout.ts#L92)

Each permanent modification on the suit, in the game's own spelling.

***

### SuitName

> `readonly` **SuitName**: `string`

Defined in: [src/equipment/suit-loadout.ts:88](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/equipment/suit-loadout.ts#L88)

The suit's grade-specific Frontier symbol, e.g. `"tacticalsuit_class5"`.

***

### SuitName\_Localised?

> `readonly` `optional` **SuitName\_Localised?**: `string`

Defined in: [src/equipment/suit-loadout.ts:90](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/equipment/suit-loadout.ts#L90)

The suit's display name, when the event states one.

***

### timestamp?

> `readonly` `optional` **timestamp?**: `string`

Defined in: [src/equipment/suit-loadout.ts:84](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/equipment/suit-loadout.ts#L84)

When the game wrote the line.
