[@elite-dangerous-almanac/core](../wiki/modules) / [ships/default-loadouts](../wiki/ships.default-loadouts) / getDefaultLoadout

# Function: getDefaultLoadout()

> **getDefaultLoadout**(`shipSymbol`): [`DefaultLoadout`](../wiki/ships.default-loadouts.Interface.DefaultLoadout) \| `null`

Defined in: [src/ships/default-loadouts.ts:78](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/default-loadouts.ts#L78)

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

getDefaultLoadout(' sidewinder ')?.symbol; // -> 'SideWinder'
getDefaultLoadout('not_a_ship'); // -> null
```
