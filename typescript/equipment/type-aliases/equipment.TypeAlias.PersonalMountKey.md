[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / PersonalMountKey

# Type Alias: PersonalMountKey

> **PersonalMountKey** = `"PrimaryWeapon1"` \| `"PrimaryWeapon2"` \| `"SecondaryWeapon"`

Defined in: [src/equipment/suits.ts:27](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/equipment/suits.ts#L27)

Frontier's own `SlotName` for a suit weapon mount, exactly as the journal spells it.

## Remarks

The `SuitLoadout`, `CreateSuitLoadout`, `SwitchSuitLoadout`, `LoadoutEquipModule` and
`LoadoutRemoveModule` events all write one of these three strings. The secondary mount
carries no number, because the game gives it none. Compare a key with `===`; it is
case-sensitive, like every other journal key.
