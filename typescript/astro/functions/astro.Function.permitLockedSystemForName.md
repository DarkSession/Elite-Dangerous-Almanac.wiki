[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / permitLockedSystemForName

# Function: permitLockedSystemForName()

> **permitLockedSystemForName**(`name`): [`PermitLockedSystem`](../wiki/astro.Interface.PermitLockedSystem) \| `null`

Defined in: [src/astro/permit-locked-systems.ts:75](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/38fef6602abe7d56745b1f9ad33ab5d880dc5241/typescript/src/astro/permit-locked-systems.ts#L75)

Find an individually permit-locked system by exact name.

## Parameters

### name

`string`

A system name in any casing, with optional surrounding whitespace.

## Returns

[`PermitLockedSystem`](../wiki/astro.Interface.PermitLockedSystem) \| `null`

The frozen catalogue record, or `null` when the name is not individually
permit-locked. Region prefixes are not checked.

## Throws

If `name` is present and not a string. A nullish
`name` is a miss, answered the way an unrecognised one is.
