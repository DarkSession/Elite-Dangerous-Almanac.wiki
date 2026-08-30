[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ProjectileRangeBoundaries

# Interface: ProjectileRangeBoundaries

Defined in: [src/ships/modules.ts:223](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/ships/modules.ts#L223)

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

Defined in: [src/ships/modules.ts:227](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/ships/modules.ts#L227)

Non-negative falloff boundary parameter observed in-game.

***

### maximumBoundary?

> `readonly` `optional` **maximumBoundary?**: `number`

Defined in: [src/ships/modules.ts:225](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/ships/modules.ts#L225)

Non-negative maximum boundary parameter observed in-game, when present.
