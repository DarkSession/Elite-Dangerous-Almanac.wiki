[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / permitLockedSystemForName

# Function: permitLockedSystemForName()

> **permitLockedSystemForName**(`name`): [`PermitLockedSystem`](../wiki/astro.Interface.PermitLockedSystem) \| `null`

Defined in: [src/astro/permit-locked-systems.ts:75](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/2eb584a5d7277eefab1452d550314f5721db5f55/typescript/src/astro/permit-locked-systems.ts#L75)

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
