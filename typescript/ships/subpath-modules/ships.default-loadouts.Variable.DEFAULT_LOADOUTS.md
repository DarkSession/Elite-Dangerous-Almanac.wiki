[@elite-dangerous-almanac/core](../wiki/modules) / [ships/default-loadouts](../wiki/ships.default-loadouts) / DEFAULT\_LOADOUTS

# Variable: DEFAULT\_LOADOUTS

> `const` **DEFAULT\_LOADOUTS**: readonly [`DefaultLoadout`](../wiki/ships.default-loadouts.Interface.DefaultLoadout)[]

Defined in: [src/ships/default-loadouts.ts:56](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/be5678fa767926bbae72af32e534fed4664c8dd4/typescript/src/ships/default-loadouts.ts#L56)

Default loadouts for every player-flyable hull, in
[SHIPS](../wiki/ships.Variable.SHIPS) catalogue order.

## Remarks

The array, records and nested module entries are deeply frozen. This module carries
module identities only and does not import the much larger outfitting catalogues.

## Example

```ts
import { DEFAULT_LOADOUTS } from '@elite-dangerous-almanac/core/ships/default-loadouts';

DEFAULT_LOADOUTS[0]?.modules.find((module) => module.slot === 'FrameShiftDrive')?.symbol;
// -> 'Int_Hyperdrive_Size2_Class1'
```
