[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / isProceduralSystemName

# Function: isProceduralSystemName()

> **isProceduralSystemName**(`name`, `options?`): `boolean`

Defined in: [src/astro/system-name.ts:289](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/astro/system-name.ts#L289)

Whether a string is a well-formed procedural system name.

## Parameters

### name

`string`

The candidate name, in any casing and with optional surrounding
  whitespace.

### options?

[`IsProceduralSystemNameOptions`](../wiki/astro.Interface.IsProceduralSystemNameOptions) = `{}`

See [IsProceduralSystemNameOptions](../wiki/astro.Interface.IsProceduralSystemNameOptions).

## Returns

`boolean`

`true` when the name parses as a procedural system name. A hand-named
system (`Sol`, `Maia`) is `false`: it is a real system, just not a procedural name. A
nullish `name` is `false` as well, matching [parseSystemName](../wiki/astro.Function.parseSystemName)'s tolerance.

## Throws

If `name` is present and not a string.

## Example

```ts
import { isProceduralSystemName } from '@elite-dangerous-almanac/core/astro/system-name';

isProceduralSystemName('Blae Eock KC-C d0');                    // -> true
isProceduralSystemName('  Blae Eock KC-C d0\n');                 // -> true
isProceduralSystemName('Pleiades Sector HR-W d1-79');           // -> true
isProceduralSystemName('Pleiades Sector HR-W d1-79', { strict: true }); // -> false
```
