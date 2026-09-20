[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / PersonalMount

# Interface: PersonalMount

Defined in: [src/equipment/suits.ts:46](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/equipment/suits.ts#L46)

One weapon mount on a suit.

## Remarks

[PersonalMount.key](#key) is Frontier's journal `SlotName`, so a `SuitLoadout`
module joins straight onto a mount without a positional index.

## Example

```ts
import { getSuitByFamily } from '@elite-dangerous-almanac/core/equipment/suits';

const suit = getSuitByFamily('tacticalsuit')!;
suit.mounts.map((mount) => mount.key);
// -> ['PrimaryWeapon1', 'PrimaryWeapon2', 'SecondaryWeapon']
suit.mounts.filter((mount) => mount.kind === 'primary').map((mount) => mount.key);
// -> ['PrimaryWeapon1', 'PrimaryWeapon2']
```

## Properties

### key

> `readonly` **key**: [`PersonalMountKey`](../wiki/equipment.TypeAlias.PersonalMountKey)

Defined in: [src/equipment/suits.ts:48](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/equipment/suits.ts#L48)

Frontier journal `SlotName`, e.g. `"PrimaryWeapon1"`.

***

### kind

> `readonly` **kind**: [`PersonalWeaponSlot`](../wiki/equipment.TypeAlias.PersonalWeaponSlot)

Defined in: [src/equipment/suits.ts:50](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/equipment/suits.ts#L50)

Which weapons the mount takes; a weapon whose `slot` equals it fits here.
