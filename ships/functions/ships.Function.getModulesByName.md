[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / getModulesByName

# Function: getModulesByName()

> **getModulesByName**(`name`, `modules?`): [`OutfittingModule`](../wiki/ships.Interface.OutfittingModule)[]

Defined in: [src/ships/modules.ts:922](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/ships/modules.ts#L922)

Every module with a given display name, in catalogue order.

## Parameters

### name

`string`

The display name as the registry spells it, e.g. `"Pulse Laser"`.
Leading/trailing whitespace and case are ignored, but matching is otherwise exact.

### modules?

readonly [`OutfittingModule`](../wiki/ships.Interface.OutfittingModule)[] = `ALL_MODULES`

Optional subset to search (see [getModuleBySymbol](../wiki/ships.Function.getModuleBySymbol)).

## Returns

[`OutfittingModule`](../wiki/ships.Interface.OutfittingModule)[]

All matching modules — the name is shared across sizes, ratings and (for
armour) hulls, so this returns an array. Empty if none match. The input array is
not modified.

## Throws

If `name` is present and not a string. A nullish
`name` is a miss, answered the way an unrecognised one is.

## Example

```ts
import { getModulesByName } from '@elite-dangerous-almanac/core/ships/modules';

getModulesByName('pulse laser').length; // -> every size/mount variant
```
