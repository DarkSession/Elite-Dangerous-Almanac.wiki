[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / PersonalMountKey

# Type Alias: PersonalMountKey

> **PersonalMountKey** = `"PrimaryWeapon1"` \| `"PrimaryWeapon2"` \| `"SecondaryWeapon"`

Defined in: [src/equipment/suits.ts:27](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/4f6f99f8e5ae83f15583fd3ddd565a8e134c3eec/typescript/src/equipment/suits.ts#L27)

Frontier's own `SlotName` for a suit weapon mount, exactly as the journal spells it.

## Remarks

The `SuitLoadout`, `CreateSuitLoadout`, `SwitchSuitLoadout`, `LoadoutEquipModule` and
`LoadoutRemoveModule` events all write one of these three strings. The secondary mount
carries no number, because the game gives it none. Compare a key with `===`; it is
case-sensitive, like every other journal key.
