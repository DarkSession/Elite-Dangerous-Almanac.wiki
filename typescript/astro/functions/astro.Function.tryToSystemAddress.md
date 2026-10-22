[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / tryToSystemAddress

# Function: tryToSystemAddress()

> **tryToSystemAddress**(`address`): `bigint` \| `null`

Defined in: [src/astro/system-address-input.ts:51](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/38fef6602abe7d56745b1f9ad33ab5d880dc5241/typescript/src/astro/system-address-input.ts#L51)

Convert a supported address representation to a `bigint`, without accepting a
value that may already have lost precision.

## Parameters

### address

[`SystemAddressInput`](../wiki/astro.TypeAlias.SystemAddressInput)

A `bigint`, a non-negative safe-integer `number` (a normally
parsed journal address), or a decimal digit `string`.

## Returns

`bigint` \| `null`

The address as a `bigint`, or `null` when the input cannot be *converted*
to one: a non-integer or unsafe `number` (beyond `2^53 - 1`, where the value has
already been rounded), a negative `number`, or a string that is not all decimal
digits. A `bigint` always passes through unchanged — whether it fits the 64-bit
address layout is the decoder's `RangeError` to raise, not a conversion failure.

## Example

```ts
import { tryToSystemAddress } from '@elite-dangerous-almanac/core/astro/system-address-input';

tryToSystemAddress(10477373803);   // -> 10477373803n
tryToSystemAddress('10477373803'); // -> 10477373803n
tryToSystemAddress(1.5);           // -> null
```
