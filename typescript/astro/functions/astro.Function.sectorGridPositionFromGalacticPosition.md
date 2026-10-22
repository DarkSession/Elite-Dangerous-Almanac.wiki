[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / sectorGridPositionFromGalacticPosition

# Function: sectorGridPositionFromGalacticPosition()

> **sectorGridPositionFromGalacticPosition**(`position`): [`SectorGridPosition`](../wiki/astro.Interface.SectorGridPosition)

Defined in: [src/astro/galaxy-grid.ts:65](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/astro/galaxy-grid.ts#L65)

The sector cube a galactic position falls in.

## Parameters

### position

[`GalacticPosition`](../wiki/astro.Interface.GalacticPosition)

Galactic position in **light-years, Sol at the origin** (a journal
`StarPos`, an EDSM/Spansh coordinate, a `ProceduralSystem.position`).

## Returns

[`SectorGridPosition`](../wiki/astro.Interface.SectorGridPosition)

The integer [SectorGridPosition](../wiki/astro.Interface.SectorGridPosition) of the 1280 ly sector cube containing
that point, ready for [sectorNameFromGridPosition](../wiki/astro.Function.sectorNameFromGridPosition).

## Throws

If the position lies outside the 128×128×128 sector grid
(i.e. outside the addressable galaxy). The message names the offending position.

## Example

```ts
import { sectorGridPositionFromGalacticPosition } from '@elite-dangerous-almanac/core/astro/galaxy-grid';

// Synuefe EN-H d11-96 sits at (751, -179, -91) per EDSM
sectorGridPositionFromGalacticPosition({ x: 751, y: -179, z: -91 });
// -> { sectorX: 39, sectorY: 31, sectorZ: 18 }
```
