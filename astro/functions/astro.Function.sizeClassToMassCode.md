[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / sizeClassToMassCode

# Function: sizeClassToMassCode()

> **sizeClassToMassCode**(`sizeClass`): `string`

Defined in: [src/astro/mass-code.ts:60](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/a23c4d4c7ad5888f73e07352036d2acb8948a75e/typescript/src/astro/mass-code.ts#L60)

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
