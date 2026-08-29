[@elite-dangerous-almanac/core](../wiki/modules) / [ships/default-loadouts](../wiki/ships.default-loadouts) / DEFAULT\_LOADOUTS

# Variable: DEFAULT\_LOADOUTS

> `const` **DEFAULT\_LOADOUTS**: readonly [`DefaultLoadout`](../wiki/ships.default-loadouts.Interface.DefaultLoadout)[]

Defined in: [src/ships/default-loadouts.ts:57](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/39cd92ffb8c1f89a4dc04a43c523093f0cd4af98/typescript/src/ships/default-loadouts.ts#L57)

Default loadouts for all 48 player-flyable hulls, in
[SHIPS](../wiki/ships.Variable.SHIPS) catalogue order.

## Remarks

The array, records and nested module entries are deeply frozen. This module carries
module identities only and does not import the much larger outfitting catalogues.

## Example

```ts
import { DEFAULT_LOADOUTS } from '@elite-dangerous-almanac/core/ships/default-loadouts';

DEFAULT_LOADOUTS.length; // -> 48
DEFAULT_LOADOUTS[0]?.modules.find((module) => module.slot === 'FrameShiftDrive')?.symbol;
// -> 'Int_Hyperdrive_Size2_Class1'
```
