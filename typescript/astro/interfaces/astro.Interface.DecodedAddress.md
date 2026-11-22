[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / DecodedAddress

# Interface: DecodedAddress

Defined in: [src/astro/system-address.ts:79](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/astro/system-address.ts#L79)

A system address decoded into its geometric components.

## Properties

### absoluteBoxel

> `readonly` **absoluteBoxel**: [`AbsoluteBoxel`](../wiki/astro.Interface.AbsoluteBoxel)

Defined in: [src/astro/system-address.ts:89](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/astro/system-address.ts#L89)

The boxel's absolute position on the per-size-class boxel grid.

***

### boxelCode

> `readonly` **boxelCode**: `number`

Defined in: [src/astro/system-address.ts:85](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/astro/system-address.ts#L85)

The boxel's base-26 index within the sector (the "boxel code").

***

### sectorGridPosition

> `readonly` **sectorGridPosition**: [`SectorGridPosition`](../wiki/astro.Interface.SectorGridPosition)

Defined in: [src/astro/system-address.ts:83](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/astro/system-address.ts#L83)

The sector's position on the galaxy grid.

***

### sequence

> `readonly` **sequence**: `number`

Defined in: [src/astro/system-address.ts:87](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/astro/system-address.ts#L87)

The system sequence number (`N2`).

***

### sizeClass

> `readonly` **sizeClass**: `number`

Defined in: [src/astro/system-address.ts:81](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/astro/system-address.ts#L81)

Size class 0–7 (mass code `a`–`h`).
