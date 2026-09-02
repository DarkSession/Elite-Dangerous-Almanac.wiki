[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / PersonalMount

# Interface: PersonalMount

Defined in: [src/equipment/suits.ts:45](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1c02123e56d2a07309757893336a1c243e6a4a19/typescript/src/equipment/suits.ts#L45)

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

Defined in: [src/equipment/suits.ts:47](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1c02123e56d2a07309757893336a1c243e6a4a19/typescript/src/equipment/suits.ts#L47)

Frontier journal `SlotName`, e.g. `"PrimaryWeapon1"`.

***

### kind

> `readonly` **kind**: [`PersonalWeaponSlot`](../wiki/equipment.TypeAlias.PersonalWeaponSlot)

Defined in: [src/equipment/suits.ts:49](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1c02123e56d2a07309757893336a1c243e6a4a19/typescript/src/equipment/suits.ts#L49)

Which weapons the mount takes; a weapon whose `slot` equals it fits here.
