[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / getPersonalToolById

# Function: getPersonalToolById()

> **getPersonalToolById**(`id`): [`PersonalTool`](../wiki/equipment.Interface.PersonalTool) \| `null`

Defined in: [src/equipment/tools.ts:111](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/equipment/tools.ts#L111)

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
