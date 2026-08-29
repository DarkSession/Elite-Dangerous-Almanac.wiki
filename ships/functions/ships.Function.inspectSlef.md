[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / inspectSlef

# Function: inspectSlef()

> **inspectSlef**(`input`): [`SlefInspection`](../wiki/ships.Interface.SlefInspection)

Defined in: [src/ships/slef.ts:476](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/slef.ts#L476)

Inspect a potentially mixed SLEF payload without silently losing malformed entries.

## Parameters

### input

`unknown`

A JSON string, SLEF envelope/array, or bare `Loadout` event.

## Returns

[`SlefInspection`](../wiki/ships.Interface.SlefInspection)

Every valid entry and an indexed diagnostic for every rejected entry.

## Throws

If a string is not valid JSON.

## Example

```ts
import { inspectSlef } from '@elite-dangerous-almanac/core/ships/slef';

const result = inspectSlef([{ Ship: 'sidewinder', Modules: [{ Slot: 'PowerPlant' }] }]);
result.diagnostics[0]?.path; // -> 'entries[0].Modules[0].Item'
```
