[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ProjectileRangeBoundaries

# Interface: ProjectileRangeBoundaries

Defined in: [src/ships/modules.ts:230](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/ships/modules.ts#L230)

In-game projectile boundary parameters that are not effective weapon ranges.

## Remarks

Values are non-negative boundary parameters. They are deliberately not stated in
metres and must not be passed to a range attenuation calculation: projectile reach
depends on projectile behavior not represented by these two numbers.

## Example

```ts
import type { ProjectileRangeBoundaries } from '@elite-dangerous-almanac/core/ships/modules';

const boundaries: ProjectileRangeBoundaries = {
  maximumBoundary: 0,
  falloffBoundary: 100000,
};
```

## Properties

### falloffBoundary

> `readonly` **falloffBoundary**: `number`

Defined in: [src/ships/modules.ts:234](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/ships/modules.ts#L234)

Non-negative falloff boundary parameter observed in-game.

***

### maximumBoundary?

> `readonly` `optional` **maximumBoundary?**: `number`

Defined in: [src/ships/modules.ts:232](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/ships/modules.ts#L232)

Non-negative maximum boundary parameter observed in-game, when present.
