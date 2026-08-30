[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / sizeClassToMassCode

# Function: sizeClassToMassCode()

> **sizeClassToMassCode**(`sizeClass`): `string`

Defined in: [src/astro/mass-code.ts:60](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f5c38728404d47f9ee9d0b99fb6c4ff29af0cb8/typescript/src/astro/mass-code.ts#L60)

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
