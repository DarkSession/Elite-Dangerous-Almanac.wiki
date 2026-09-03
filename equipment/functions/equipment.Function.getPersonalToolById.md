[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / getPersonalToolById

# Function: getPersonalToolById()

> **getPersonalToolById**(`id`): [`PersonalTool`](../wiki/equipment.Interface.PersonalTool) \| `null`

Defined in: [src/equipment/tools.ts:112](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/ab5c7b4137f5156b390783e5dc627d711bb8bf56/typescript/src/equipment/tools.ts#L112)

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
