[@elite-dangerous-almanac/core](../wiki/modules) / [ships/default-loadouts](../wiki/ships.default-loadouts) / getDefaultLoadout

# Function: getDefaultLoadout()

> **getDefaultLoadout**(`shipSymbol`): [`DefaultLoadout`](../wiki/ships.default-loadouts.Interface.DefaultLoadout) \| `null`

Defined in: [src/ships/default-loadouts.ts:79](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/default-loadouts.ts#L79)

Look up a hull's default module loadout by Frontier symbol, case-insensitively.

## Parameters

### shipSymbol

`string`

Hull symbol, e.g. `"SideWinder"`. Leading/trailing whitespace
and case are ignored.

## Returns

[`DefaultLoadout`](../wiki/ships.default-loadouts.Interface.DefaultLoadout) \| `null`

The deeply frozen default loadout, or `null` when the hull is unknown.

## Throws

If `shipSymbol` is present and not a string. A nullish value is
a miss, like any other unrecognised symbol.

## Example

```ts
import { getDefaultLoadout } from '@elite-dangerous-almanac/core/ships/default-loadouts';

getDefaultLoadout(' sidewinder ')?.modules.length; // -> 16
getDefaultLoadout('not_a_ship'); // -> null
```
