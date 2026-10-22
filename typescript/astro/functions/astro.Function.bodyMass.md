[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / bodyMass

# Function: bodyMass()

> **bodyMass**(`body`): `number` \| `null`

Defined in: [src/astro/body-physics.ts:104](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/astro/body-physics.ts#L104)

A body's mass in kilograms, whichever unit the scan wrote it in.

## Parameters

### body

[`BodyProperties`](../wiki/astro.Interface.BodyProperties)

The body. A planet or moon carries
[MassEM](../wiki/astro.Interface.BodyProperties#massem) (Earth masses), a star
[StellarMass](../wiki/astro.Interface.BodyProperties#stellarmass) (solar masses).

## Returns

`number` \| `null`

The mass in kilograms, or `null` when the scan wrote neither field usably. When
a record carries both — which no journal line does — `MassEM` is the one read.

## Throws

If `body` is not an object.

## Example

```ts
import { bodyMass } from '@elite-dangerous-almanac/core/astro/body-physics';

bodyMass({ MassEM: 1 }); // -> 5.972e24
bodyMass({ StellarMass: 1 }); // -> 1.989e30
bodyMass({ Radius: 6_371_000 }); // -> null
```
