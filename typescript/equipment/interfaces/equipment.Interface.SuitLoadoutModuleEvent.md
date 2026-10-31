[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / SuitLoadoutModuleEvent

# Interface: SuitLoadoutModuleEvent

Defined in: [src/equipment/suit-loadout.ts:56](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/equipment/suit-loadout.ts#L56)

One weapon entry in a journal suit-loadout event.

## Properties

### Class

> `readonly` **Class**: `number`

Defined in: [src/equipment/suit-loadout.ts:66](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/equipment/suit-loadout.ts#L66)

The weapon's Pioneer Supplies grade, 1–5.

***

### ModuleName

> `readonly` **ModuleName**: `string`

Defined in: [src/equipment/suit-loadout.ts:62](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/equipment/suit-loadout.ts#L62)

The weapon's Frontier symbol, e.g. `"wpn_m_launcher_rocket_sauto"`.

***

### ModuleName\_Localised?

> `readonly` `optional` **ModuleName\_Localised?**: `string`

Defined in: [src/equipment/suit-loadout.ts:64](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/equipment/suit-loadout.ts#L64)

The weapon's display name, when the event states one.

***

### SlotName

> `readonly` **SlotName**: `string`

Defined in: [src/equipment/suit-loadout.ts:58](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/equipment/suit-loadout.ts#L58)

The mount it occupies, e.g. `"PrimaryWeapon1"`.

***

### SuitModuleID?

> `readonly` `optional` **SuitModuleID?**: `number`

Defined in: [src/equipment/suit-loadout.ts:60](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/equipment/suit-loadout.ts#L60)

The owned weapon instance's id.

***

### WeaponMods?

> `readonly` `optional` **WeaponMods?**: readonly `string`[]

Defined in: [src/equipment/suit-loadout.ts:68](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/equipment/suit-loadout.ts#L68)

Each permanent modification on the weapon, in the game's own spelling.
