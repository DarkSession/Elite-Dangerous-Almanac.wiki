[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / boxelCodeToLetters

# Function: boxelCodeToLetters()

> **boxelCodeToLetters**(`boxelCode`): [`BoxelLetters`](../wiki/astro.Interface.BoxelLetters)

Defined in: [src/astro/system-name.ts:119](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/astro/system-name.ts#L119)

Unpack a base-26 boxel code into its `(l1, l2, l3, n1)` letter code — the inverse
of [lettersToBoxelCode](../wiki/astro.Function.lettersToBoxelCode).

## Parameters

### boxelCode

`number`

The packed base-26 boxel code, as `decodeSystemAddress` returns.
  Must be a non-negative integer [lettersToBoxelCode](../wiki/astro.Function.lettersToBoxelCode) could have packed.

## Returns

[`BoxelLetters`](../wiki/astro.Interface.BoxelLetters)

The three letter indices (`0`–`25` each) and the boxel number `n1`.

## Throws

If `boxelCode` is not an integer between 0 and the largest
exactly packable code — no such code can be packed, and a negative one would yield
letters outside `0`–`25`.

## Example

```ts
import { boxelCodeToLetters, lettersToBoxelCode } from '@elite-dangerous-almanac/core/astro/system-name';

boxelCodeToLetters(lettersToBoxelCode(4, 13, 7, 11)); // -> { l1: 4, l2: 13, l3: 7, n1: 11 }
```
