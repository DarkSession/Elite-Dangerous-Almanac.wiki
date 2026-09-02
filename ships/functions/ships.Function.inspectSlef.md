[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / inspectSlef

# Function: inspectSlef()

> **inspectSlef**(`input`): [`SlefInspection`](../wiki/ships.Interface.SlefInspection)

Defined in: [src/ships/slef.ts:476](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/ships/slef.ts#L476)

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
