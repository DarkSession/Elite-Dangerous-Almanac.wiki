[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / decodeModSystemAddress

# Function: decodeModSystemAddress()

> **decodeModSystemAddress**(`id64`): [`DecodedAddress`](../wiki/astro.Interface.DecodedAddress)

Defined in: [src/astro/system-address.ts:305](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/astro/system-address.ts#L305)

Decode a **modulated** system address into its geometric components.

## Parameters

### id64

[`SystemAddressInput`](../wiki/astro.TypeAlias.SystemAddressInput)

The 64-bit modulated system address, as a `bigint`, a safe-integer
`number`, or a decimal `string` (see [SystemAddressInput](../wiki/astro.TypeAlias.SystemAddressInput)). A modulated
address packs the sector into the high bits, so it routinely exceeds `2^53`;
those values must be supplied as a `bigint` or string because a JS `number` has
already lost precision.

## Returns

[`DecodedAddress`](../wiki/astro.Interface.DecodedAddress)

The decoded components (same shape as [decodeSystemAddress](../wiki/astro.Function.decodeSystemAddress)).

## Remarks

The modulated form is an alternative bit-layout of the *same* system, used by
some community tools and data dumps. If you have a normal `id64` (the usual
case — journal, EDSM, EDDN, Spansh all use it), reach for
[decodeSystemAddress](../wiki/astro.Function.decodeSystemAddress) instead; use this only when a source specifically
hands you a modulated address.

## Throws

If `id64` is not a usable address representation.

## Throws

If `id64` is negative or does not fit in 64 bits.

## Example

```ts
import { decodeModSystemAddress } from '@elite-dangerous-almanac/core/astro/system-address';

declare const modAddressFromSomeTool: bigint;

decodeModSystemAddress(modAddressFromSomeTool).sectorGridPosition;
// -> { sectorX, sectorY, sectorZ }
```
