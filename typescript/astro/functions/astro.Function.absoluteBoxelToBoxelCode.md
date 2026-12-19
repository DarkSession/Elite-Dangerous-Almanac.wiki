[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / absoluteBoxelToBoxelCode

# Function: absoluteBoxelToBoxelCode()

> **absoluteBoxelToBoxelCode**(`sizeClass`, `absoluteBoxel`, `origin`): `number` \| `null`

Defined in: [src/astro/system-address.ts:177](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/astro/system-address.ts#L177)

Boxel code (base-26 index) of an absolute boxel relative to a region origin,
or `null` when the boxel does not sit inside that region.

Used by the hand-authored-sector override: the same physical boxel yields a
different boxel code under a hand-authored region whose origin differs from
the procedural sector's. This is the inverse of [boxelCodeToAbsoluteBoxel](../wiki/astro.Function.boxelCodeToAbsoluteBoxel).

## Parameters

### sizeClass

`number`

Size class 0–7 (mass code `a`–`h`).

### absoluteBoxel

[`AbsoluteBoxel`](../wiki/astro.Interface.AbsoluteBoxel)

The boxel's absolute grid indices, as
[decodeSystemAddress](../wiki/astro.Function.decodeSystemAddress) returns in `absoluteBoxel`.

### origin

[`NamingRegionOrigin`](../wiki/astro.Interface.NamingRegionOrigin)

The region origin to measure against (internal units, 32 per
light-year), from `./naming-region-origins`.

## Returns

`number` \| `null`

The base-26 boxel code within that region, or `null` when the boxel lies
outside the region or the origin has a negative coordinate.

## Example

```ts
import { resolveNamingRegionOrigin } from '@elite-dangerous-almanac/core/astro/naming-region-origins';
import { absoluteBoxelToBoxelCode, decodeSystemAddress } from '@elite-dangerous-almanac/core/astro/system-address';

declare const id64: bigint;

const { sizeClass, absoluteBoxel } = decodeSystemAddress(id64);
absoluteBoxelToBoxelCode(sizeClass, absoluteBoxel, resolveNamingRegionOrigin('Pleiades Sector')!);
```
