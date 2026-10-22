[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / getNebulaByName

# Function: getNebulaByName()

> **getNebulaByName**(`name`, `nebulae`): [`Nebula`](../wiki/astro.Interface.Nebula) \| `null`

Defined in: [src/astro/nebulae.ts:274](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/38fef6602abe7d56745b1f9ad33ab5d880dc5241/typescript/src/astro/nebulae.ts#L274)

Look up a nebula by name (case-insensitive).

## Parameters

### name

`string`

The nebula name as the catalogue spells it, e.g.
`"Witch Head Nebula"`. Matching ignores case and surrounding whitespace on both the
argument and the catalogue's own `name`, but is otherwise exact — including any
parenthetical community name (`"Aemonz WZ-Y e6771 (Lazurite Nebula)"`), so pass the
whole string. A record whose `name` is not a string never matches.

### nebulae

readonly [`Nebula`](../wiki/astro.Interface.Nebula)[]

The catalogue to search (see [nearestNebulae](../wiki/astro.Function.nearestNebulae)).

## Returns

[`Nebula`](../wiki/astro.Interface.Nebula) \| `null`

The matching [Nebula](../wiki/astro.Interface.Nebula), or `null` if the catalogue holds no nebula
of that name. Only the catalogue you pass is searched — a real nebula will not
be found in `PLANETARY_NEBULAE`.

## Throws

If `name` is present and not a string. A nullish
`name` is a miss, answered the way an unrecognised one is.

## Example

```ts
import { getNebulaByName } from '@elite-dangerous-almanac/core/astro/nebulae';
import { REAL_NEBULAE } from '@elite-dangerous-almanac/core/astro/nebulae-real';

getNebulaByName('witch head nebula', REAL_NEBULAE)?.system;
// -> 'Witch Head Sector RY-R b4-0'
```
