[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / SectorGridPosition

# Interface: SectorGridPosition

Defined in: [src/astro/sector-name.ts:42](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/astro/sector-name.ts#L42)

Integer position of a sector on the galaxy's sector grid.

Each axis indexes a 1280 ly cube. `x` and `z` span the full 7-bit range
(0–127); `y` only reaches 0–63 for real systems (the system-address format has
a 6-bit y field), but the naming algorithm itself treats all three as 7-bit.

## Example

```ts
import type { SectorGridPosition } from '@elite-dangerous-almanac/core/astro/sector-name';

const sector: SectorGridPosition = { sectorX: 39, sectorY: 31, sectorZ: 18 };
```

## Properties

### sectorX

> `readonly` **sectorX**: `number`

Defined in: [src/astro/sector-name.ts:44](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/astro/sector-name.ts#L44)

Sector index along the galactic X axis (0–127).

***

### sectorY

> `readonly` **sectorY**: `number`

Defined in: [src/astro/sector-name.ts:46](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/astro/sector-name.ts#L46)

Sector index along the galactic Y axis (0–63 for addressable systems).

***

### sectorZ

> `readonly` **sectorZ**: `number`

Defined in: [src/astro/sector-name.ts:48](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/astro/sector-name.ts#L48)

Sector index along the galactic Z axis (0–127).
