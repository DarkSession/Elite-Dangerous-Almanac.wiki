[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / parseSlef

# Function: parseSlef()

> **parseSlef**(`input`): [`SlefEntry`](../wiki/ships.Interface.SlefEntry)[]

Defined in: [src/ships/slef.ts:572](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/slef.ts#L572)

Parse a SLEF export into its entries.

## Parameters

### input

`unknown`

Either the SLEF JSON **string** or an already-parsed object.
Accepted shapes, in order of leniency:
- the standard array `[{ header, data }, ...]`;
- a single `{ header, data }` object;
- a bare journal `Loadout` event (`{ Ship, Modules, ... }`) — wrapped in an entry
  with an empty synthetic header.
Every returned header, loadout, module and engineering modifier is runtime-checked
against the public record shape. Parsing is strict: one malformed entry rejects the
whole payload. Use [inspectSlef](../wiki/ships.Function.inspectSlef) to recover valid entries from a mixed payload.

## Returns

[`SlefEntry`](../wiki/ships.Interface.SlefEntry)[]

The entries, in export order — never empty (a parse that finds no valid
entry throws instead).

## Throws

If `input` is a string that is not valid JSON.

## Throws

If the payload is empty or any entry, header, loadout, module or
engineering field is malformed.

## Example

```ts
import { parseSlef } from '@elite-dangerous-almanac/core/ships/slef';

declare const slefJsonString: string;

const [entry] = parseSlef(slefJsonString);
entry?.data.Ship; // -> 'explorer_nx'
```
