[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / stringifySlef

# Function: stringifySlef()

> **stringifySlef**(`slef`, `options?`): `string`

Defined in: [src/ships/slef.ts:657](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/ships/slef.ts#L657)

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
