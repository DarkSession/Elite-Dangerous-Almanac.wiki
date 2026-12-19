[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / getPersonalToolById

# Function: getPersonalToolById()

> **getPersonalToolById**(`id`): [`PersonalTool`](../wiki/equipment.Interface.PersonalTool) \| `null`

Defined in: [src/equipment/tools.ts:111](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/equipment/tools.ts#L111)

Look up a suit tool by its library id, case-insensitively.

## Parameters

### id

`string`

Library id such as `"energylink"`, matched case-insensitively after
trimming surrounding whitespace.

## Returns

[`PersonalTool`](../wiki/equipment.Interface.PersonalTool) \| `null`

The frozen tool record, or `null` when unknown.

## Throws

If `id` is present and not a string. A nullish id is a miss,
answered like an unrecognised one.

## Example

```ts
import { getPersonalToolById } from '@elite-dangerous-almanac/core/equipment/tools';
getPersonalToolById('arc-cutter')?.suitFamilies; // -> ['utilitysuit']
```
