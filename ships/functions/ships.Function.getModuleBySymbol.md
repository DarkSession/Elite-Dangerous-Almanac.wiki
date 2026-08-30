[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / getModuleBySymbol

# Function: getModuleBySymbol()

> **getModuleBySymbol**(`symbol`, `modules?`): [`OutfittingModule`](../wiki/ships.Interface.OutfittingModule) \| `null`

Defined in: [src/ships/modules.ts:889](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/modules.ts#L889)

Look up a module by its internal symbol, case-insensitively.

## Parameters

### symbol

`string`

The internal identifier, e.g. `"Hpt_PulseLaser_Fixed_Small"`.
Leading/trailing whitespace and case are ignored, so the journal's lower-cased
form resolves too.

### modules?

readonly [`OutfittingModule`](../wiki/ships.Interface.OutfittingModule)[] = `ALL_MODULES`

Optional subset to search instead of all 1194 modules —
`CORE_MODULES`, `INTERNAL_MODULES`, `HARDPOINT_MODULES`, `UTILITY_MODULES`, or any
array you have filtered yourself. Omit it unless you specifically want to exclude
the other categories; a symbol is unique across all four.

## Returns

[`OutfittingModule`](../wiki/ships.Interface.OutfittingModule) \| `null`

The matching [OutfittingModule](../wiki/ships.Interface.OutfittingModule), or `null` if no module has that
symbol.

## Throws

If `symbol` is present and not a string. A nullish
`symbol` is a miss, answered the way an unrecognised one is.

## Example

```ts
import { getModuleBySymbol } from '@elite-dangerous-almanac/core/ships/modules';

getModuleBySymbol('hpt_pulselaser_fixed_small')?.class; // -> 1
```
