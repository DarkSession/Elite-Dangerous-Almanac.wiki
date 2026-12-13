[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / SystemNameParts

# Interface: SystemNameParts

Defined in: [src/astro/system-name.ts:31](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/astro/system-name.ts#L31)

The parsed parts of a procedural system name. Letters and mass code are stored
as zero-based indices, not characters, so they can feed the address encoder
directly.

## Properties

### l1

> `readonly` **l1**: `number`

Defined in: [src/astro/system-name.ts:35](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/astro/system-name.ts#L35)

First boxel letter, 0–25 (`A`–`Z`).

***

### l2

> `readonly` **l2**: `number`

Defined in: [src/astro/system-name.ts:37](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/astro/system-name.ts#L37)

Second boxel letter, 0–25.

***

### l3

> `readonly` **l3**: `number`

Defined in: [src/astro/system-name.ts:39](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/astro/system-name.ts#L39)

Third boxel letter, 0–25.

***

### massCode

> `readonly` **massCode**: `number`

Defined in: [src/astro/system-name.ts:41](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/astro/system-name.ts#L41)

Mass code as a 0–7 size class (`a`–`h`).

***

### n1

> `readonly` **n1**: `number`

Defined in: [src/astro/system-name.ts:43](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/astro/system-name.ts#L43)

High boxel index (the `N1` before the hyphen); 0 when the name omits it.

***

### n2

> `readonly` **n2**: `number`

Defined in: [src/astro/system-name.ts:45](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/astro/system-name.ts#L45)

System sequence number (`N2`).

***

### regionName

> `readonly` **regionName**: `string`

Defined in: [src/astro/system-name.ts:33](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/astro/system-name.ts#L33)

The region (sector) name, as written — casing is fixed up on canonicalize.
