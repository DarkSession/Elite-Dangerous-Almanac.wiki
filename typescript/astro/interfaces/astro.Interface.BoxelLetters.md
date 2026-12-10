[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / BoxelLetters

# Interface: BoxelLetters

Defined in: [src/astro/system-name.ts:91](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/astro/system-name.ts#L91)

A boxel's letter code unpacked — the `EN-H …11` half of a procedural name.

## Remarks

The same four fields [SystemNameParts](../wiki/astro.Interface.SystemNameParts) carries, without the region name, mass
code and sequence that complete a name.

## Example

```ts
import { boxelCodeToLetters } from '@elite-dangerous-almanac/core/astro/system-name';
import type { BoxelLetters } from '@elite-dangerous-almanac/core/astro/system-name';

const code: BoxelLetters = boxelCodeToLetters(198_410);
// -> { l1: 4, l2: 13, l3: 7, n1: 11 }, the 'EN-H …11' boxel
```

## Properties

### l1

> `readonly` **l1**: `number`

Defined in: [src/astro/system-name.ts:93](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/astro/system-name.ts#L93)

First letter as a zero-based index, `0`–`25`.

***

### l2

> `readonly` **l2**: `number`

Defined in: [src/astro/system-name.ts:95](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/astro/system-name.ts#L95)

Second letter as a zero-based index, `0`–`25`.

***

### l3

> `readonly` **l3**: `number`

Defined in: [src/astro/system-name.ts:97](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/astro/system-name.ts#L97)

Third letter as a zero-based index, `0`–`25`.

***

### n1

> `readonly` **n1**: `number`

Defined in: [src/astro/system-name.ts:99](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/astro/system-name.ts#L99)

The boxel number that follows the letters (`d11-96` → `11`).
