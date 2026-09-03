[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / PersonalMountKey

# Type Alias: PersonalMountKey

> **PersonalMountKey** = `"PrimaryWeapon1"` \| `"PrimaryWeapon2"` \| `"SecondaryWeapon"`

Defined in: [src/equipment/suits.ts:26](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9bcf8bc40d02fb992133fecd9a9d4bcb80968470/typescript/src/equipment/suits.ts#L26)

Frontier's own `SlotName` for a suit weapon mount, exactly as the journal spells it.

## Remarks

The `SuitLoadout`, `CreateSuitLoadout`, `SwitchSuitLoadout`, `LoadoutEquipModule` and
`LoadoutRemoveModule` events all write one of these three strings. The secondary mount
carries no number, because the game gives it none. Compare a key with `===`; it is
case-sensitive, like every other journal key.
