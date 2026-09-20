[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / stringifySlef

# Function: stringifySlef()

> **stringifySlef**(`slef`, `options?`): `string`

Defined in: [src/ships/slef.ts:657](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/slef.ts#L657)

Serialise a SLEF export to its JSON string.

## Parameters

### slef

[`Slef`](../wiki/ships.TypeAlias.Slef)

The entries, as [toSlef](../wiki/ships.Function.toSlef) returns them.

### options?

[`SlefStringifyOptions`](../wiki/ships.Interface.SlefStringifyOptions) = `{}`

Formatting. Compact by default.

## Returns

`string`

The JSON text.

## Example

```ts
import { stringifySlef } from '@elite-dangerous-almanac/core/ships/slef';
import type { Slef } from '@elite-dangerous-almanac/core/ships/slef';

declare const slef: Slef;

stringifySlef(slef, { indent: 2 }); // human-readable, for writing to a file
```
