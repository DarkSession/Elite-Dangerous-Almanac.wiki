[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / massCodeToSizeClass

# Function: massCodeToSizeClass()

> **massCodeToSizeClass**(`code`): `number`

Defined in: [src/astro/mass-code.ts:38](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/astro/mass-code.ts#L38)

Convert a mass-code letter to its 0–7 size class.

## Parameters

### code

`string`

A single letter `a`–`h` (case-insensitive).

## Returns

`number`

The size class 0–7.

## Throws

If `code` is not a string. A mass code is a required argument
rather than a key to search for, so a missing one is loud too.

## Throws

If `code` is a string but not a single letter in `a`–`h`.

## Example

```ts
import { massCodeToSizeClass } from '@elite-dangerous-almanac/core/astro/mass-code';

massCodeToSizeClass('d'); // -> 3
```
