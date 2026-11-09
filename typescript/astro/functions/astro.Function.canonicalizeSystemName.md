[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / canonicalizeSystemName

# Function: canonicalizeSystemName()

> **canonicalizeSystemName**(`name`): `string` \| `null`

Defined in: [src/astro/system-name.ts:246](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/astro/system-name.ts#L246)

Fix the casing of a system name. Procedural regions are round-tripped through
the grid; catalogued hand-authored regions are looked up case-insensitively.
Unknown region strings are left untouched so syntactic parsing remains separate
from address encodability.

## Parameters

### name

`string`

A system name in any casing, with optional surrounding whitespace.

## Returns

`string` \| `null`

The canonically-cased name, or `null` if it is not a system name — including
a nullish `name`, which [parseSystemName](../wiki/astro.Function.parseSystemName) tolerates on this path too.

## Throws

If `name` is present and not a string.
