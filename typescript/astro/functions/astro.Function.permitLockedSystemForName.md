[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / permitLockedSystemForName

# Function: permitLockedSystemForName()

> **permitLockedSystemForName**(`name`): [`PermitLockedSystem`](../wiki/astro.Interface.PermitLockedSystem) \| `null`

Defined in: [src/astro/permit-locked-systems.ts:75](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/astro/permit-locked-systems.ts#L75)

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
