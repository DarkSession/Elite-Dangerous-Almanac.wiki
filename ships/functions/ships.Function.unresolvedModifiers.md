[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / unresolvedModifiers

# Function: unresolvedModifiers()

> **unresolvedModifiers**(`variant`): `string`[]

Defined in: [src/ships/pre-engineered-stats.ts:392](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1ae5d4fd8bcfd0b69c419a2e2d9eb92d351c4ff4/typescript/src/ships/pre-engineered-stats.ts#L392)

The labels a variant modifies that cannot be computed for its particular base module.

This includes labels the catalogues do not model at all and known fields whose base
value is absent from this particular module. Reporting these labels lets a consumer
distinguish "this variant changes nothing else" from "this catalogue cannot say".
Every catalogue variant returns an empty array.

## Parameters

### variant

[`PreEngineeredVariant`](../wiki/ships.Interface.PreEngineeredVariant)

A pre-engineered variant.

## Returns

`string`[]

The unresolvable labels, in the variant's own order.

## Example

```ts
import type { PreEngineeredVariant } from '@elite-dangerous-almanac/core/ships/pre-engineered';
import { unresolvedModifiers } from '@elite-dangerous-almanac/core/ships/pre-engineered-stats';

declare const railgun: PreEngineeredVariant;

unresolvedModifiers(railgun); // -> []  (every label it changes resolves)
```
