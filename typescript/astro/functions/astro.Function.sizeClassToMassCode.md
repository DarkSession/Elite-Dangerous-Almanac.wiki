[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / sizeClassToMassCode

# Function: sizeClassToMassCode()

> **sizeClassToMassCode**(`sizeClass`): `string`

Defined in: [src/astro/mass-code.ts:60](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/astro/mass-code.ts#L60)

Convert a 0–7 size class to its mass-code letter.

## Parameters

### sizeClass

`number`

An integer 0–7.

## Returns

`string`

The mass-code letter `a`–`h`.

## Throws

If `sizeClass` is outside 0–7.

## Example

```ts
import { sizeClassToMassCode } from '@elite-dangerous-almanac/core/astro/mass-code';

sizeClassToMassCode(3); // -> 'd'
```
