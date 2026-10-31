[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / FittedPersonalWeapon

# Interface: FittedPersonalWeapon

Defined in: [src/equipment/suit-loadout.ts:122](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/equipment/suit-loadout.ts#L122)

One weapon an event puts on a suit mount, resolved against the weapon catalogue.

## Properties

### grade

> `readonly` **grade**: [`EquipmentGrade`](../wiki/equipment.TypeAlias.EquipmentGrade)

Defined in: [src/equipment/suit-loadout.ts:130](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/equipment/suit-loadout.ts#L130)

The weapon's grade, from the event's `Class`.

***

### metrics

> `readonly` **metrics**: [`PersonalWeaponMetrics`](../wiki/equipment.Interface.PersonalWeaponMetrics)

Defined in: [src/equipment/suit-loadout.ts:153](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/equipment/suit-loadout.ts#L153)

What the weapon does per second at this grade, with [modifiers](#modifiers) folded in.

***

### modifications

> `readonly` **modifications**: readonly [`FittedPersonalModification`](../wiki/equipment.Interface.FittedPersonalModification)[]

Defined in: [src/equipment/suit-loadout.ts:136](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/equipment/suit-loadout.ts#L136)

Each modification the catalogues resolved, in the order the event lists them.
Anything the event stated and this leaves out is in
[SuitLoadout.importOutcomes](../wiki/equipment.Interface.SuitLoadout#importoutcomes).

***

### modifiers

> `readonly` **modifiers**: readonly [`PersonalModifier`](../wiki/equipment.Interface.PersonalModifier)[]

Defined in: [src/equipment/suit-loadout.ts:147](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/equipment/suit-loadout.ts#L147)

Every modifier that acts on this weapon, ready for `applyPersonalModifiers`.

#### Remarks

This includes the suit's own modifiers that name a stat the weapon carries: Extra
Ammo Capacity is a suit modification and multiplies a *weapon's* `reserveAmmo`, so
one list answers for the weapon and a consumer does not have to know which
equipment the recipe sits on. That is also why nothing is ever concatenated onto
it: adding [SuitLoadout.modifiers](../wiki/equipment.Interface.SuitLoadout#modifiers) multiplies those factors in a second time.

***

### moduleId

> `readonly` **moduleId**: `number` \| `null`

Defined in: [src/equipment/suit-loadout.ts:126](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/equipment/suit-loadout.ts#L126)

The owned weapon instance's id, or `null` when the event states none.

***

### mount

> `readonly` **mount**: [`PersonalMountKey`](../wiki/equipment.TypeAlias.PersonalMountKey)

Defined in: [src/equipment/suit-loadout.ts:124](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/equipment/suit-loadout.ts#L124)

The mount, in the catalogue's spelling, whatever spelling the event used.

***

### reloadSpeed

> `readonly` **reloadSpeed**: `boolean`

Defined in: [src/equipment/suit-loadout.ts:149](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/equipment/suit-loadout.ts#L149)

Whether Reload Speed is fitted, which selects `weapon.reloadTime.upgraded`.

***

### scope

> `readonly` **scope**: `boolean`

Defined in: [src/equipment/suit-loadout.ts:151](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/equipment/suit-loadout.ts#L151)

Whether Scope is fitted, which selects `weapon.scopeMagnification.upgraded`.

***

### weapon

> `readonly` **weapon**: [`PersonalWeapon`](../wiki/equipment.Interface.PersonalWeapon)

Defined in: [src/equipment/suit-loadout.ts:128](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/equipment/suit-loadout.ts#L128)

The weapon.
