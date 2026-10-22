[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / SuitLoadout

# Interface: SuitLoadout

Defined in: [src/equipment/suit-loadout.ts:204](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/equipment/suit-loadout.ts#L204)

One imported suit loadout: the suit, its modifications, and the weapon at each mount.

## Remarks

Every field is a frozen fact the event stated or the catalogues resolved. Read a mount
with `loadout.weapons.find((fitted) => fitted.mount === 'PrimaryWeapon1')`; an absent
one holds no weapon, which is what the game writes for an empty mount.

## Properties

### grade

> `readonly` **grade**: [`EquipmentGrade`](../wiki/equipment.TypeAlias.EquipmentGrade)

Defined in: [src/equipment/suit-loadout.ts:208](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/equipment/suit-loadout.ts#L208)

The suit's grade, from its Frontier symbol.

***

### importOutcomes

> `readonly` **importOutcomes**: readonly [`SuitLoadoutImportOutcome`](../wiki/equipment.Interface.SuitLoadoutImportOutcome)[]

Defined in: [src/equipment/suit-loadout.ts:244](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/equipment/suit-loadout.ts#L244)

Everything the event stated that the import left out, as
`ships/ship-loadout` reports its own import changes.

***

### loadoutId

> `readonly` **loadoutId**: `number` \| `null`

Defined in: [src/equipment/suit-loadout.ts:214](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/equipment/suit-loadout.ts#L214)

The saved loadout's id, or `null` when the event states none.

***

### modifications

> `readonly` **modifications**: readonly [`FittedPersonalModification`](../wiki/equipment.Interface.FittedPersonalModification)[]

Defined in: [src/equipment/suit-loadout.ts:221](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/equipment/suit-loadout.ts#L221)

Each modification the catalogues resolved, in the order the event lists them.
Anything the event stated and this leaves out is in [importOutcomes](#importoutcomes).

***

### modifiers

> `readonly` **modifiers**: readonly [`PersonalModifier`](../wiki/equipment.Interface.PersonalModifier)[]

Defined in: [src/equipment/suit-loadout.ts:237](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/equipment/suit-loadout.ts#L237)

Every modifier the suit's modifications carry, ready for `applyPersonalModifiers`.

#### Remarks

A modifier here names a stat of whatever the recipe changes. Most name a suit
stat; Extra Ammo Capacity names a weapon's `reserveAmmo` and Reduced Tool Battery
Consumption names a tool's `toolEnergyDrain`. `applyPersonalModifiers` reads one
stat at a time, so pass the base the stat belongs to and the rest are skipped.

**Never concatenate this list with a weapon's own.**
[FittedPersonalWeapon.modifiers](../wiki/equipment.Interface.FittedPersonalWeapon#modifiers) already carries the suit modifiers that act
on that weapon, so a joined list multiplies them in twice: the reserve of a weapon
behind Extra Ammo Capacity reads 1.5× from either list alone, and 2.25× from both.
Use the weapon's list for a weapon stat, and this one for a suit or tool stat.

***

### name

> `readonly` **name**: `string` \| `null`

Defined in: [src/equipment/suit-loadout.ts:216](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/equipment/suit-loadout.ts#L216)

The player-given loadout name, or `null` when the event states none.

***

### stats

> `readonly` **stats**: [`SuitGrade`](../wiki/equipment.Interface.SuitGrade)

Defined in: [src/equipment/suit-loadout.ts:210](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/equipment/suit-loadout.ts#L210)

The suit's stats at [grade](#grade).

***

### suit

> `readonly` **suit**: [`Suit`](../wiki/equipment.Interface.Suit)

Defined in: [src/equipment/suit-loadout.ts:206](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/equipment/suit-loadout.ts#L206)

The suit model.

***

### suitId

> `readonly` **suitId**: `number` \| `null`

Defined in: [src/equipment/suit-loadout.ts:212](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/equipment/suit-loadout.ts#L212)

The owned suit instance's id, or `null` when the event states none.

***

### weapons

> `readonly` **weapons**: readonly [`FittedPersonalWeapon`](../wiki/equipment.Interface.FittedPersonalWeapon)[]

Defined in: [src/equipment/suit-loadout.ts:239](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/equipment/suit-loadout.ts#L239)

The weapon at each occupied mount, in the order the event lists them.
