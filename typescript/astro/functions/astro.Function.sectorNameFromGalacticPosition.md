[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / sectorNameFromGalacticPosition

# Function: sectorNameFromGalacticPosition()

> **sectorNameFromGalacticPosition**(`position`): `string`

Defined in: [src/astro/galaxy-grid.ts:105](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/astro/galaxy-grid.ts#L105)

The procedural sector name for a galactic position.

The one-call form of [sectorGridPositionFromGalacticPosition](../wiki/astro.Function.sectorGridPositionFromGalacticPosition) followed by
[sectorNameFromGridPosition](../wiki/astro.Function.sectorNameFromGridPosition) — "which sector is this point in?".

## Parameters

### position

[`GalacticPosition`](../wiki/astro.Interface.GalacticPosition)

Galactic position in **light-years, Sol at the origin**.

## Returns

`string`

The canonically-cased procedural sector name (e.g. `Synuefe`,
`Blae Eock`).

## Throws

If the position lies outside the sector grid, or the grid
slot has no procedurally assigned name.

## Remarks

This is always the *procedural* sector. A system inside a hand-authored region
(Pleiades, Coalsack, …) is named after that region instead — resolve those with
[findHandAuthoredRegionAt](../wiki/astro.Function.findHandAuthoredRegionAt) from `./hand-authored-regions`.

## Example

```ts
import { sectorNameFromGalacticPosition } from '@elite-dangerous-almanac/core/astro/galaxy-grid';

sectorNameFromGalacticPosition({ x: 751, y: -179, z: -91 }); // -> 'Synuefe'
```
