[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / bulkDensity

# Function: bulkDensity()

> **bulkDensity**(`body`): `number` \| `null`

Defined in: [src/astro/body-physics.ts:133](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/astro/body-physics.ts#L133)

A body's mean density, in kg/m³ — its mass spread evenly through a sphere of its radius.

## Parameters

### body

[`BodyProperties`](../wiki/astro.Interface.BodyProperties)

The body. Needs a mass ([bodyMass](../wiki/astro.Function.bodyMass)) and
[Radius](../wiki/astro.Interface.BodyProperties#radius).

## Returns

`number` \| `null`

Density in kg/m³, or `null` when either is missing. The scale is wide: an icy
moon reads near 1000, rock and metal a few thousand, a neutron star around 10¹⁷.

## Throws

If `body` is not an object.

## Example

```ts
import { bulkDensity } from '@elite-dangerous-almanac/core/astro/body-physics';

// Earth: one Earth mass in a 6371 km sphere.
bulkDensity({ MassEM: 1, Radius: 6_371_000 }); // -> 5513.2…
```
