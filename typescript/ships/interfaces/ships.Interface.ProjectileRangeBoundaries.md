[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ProjectileRangeBoundaries

# Interface: ProjectileRangeBoundaries

Defined in: [src/ships/modules.ts:241](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L241)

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

Defined in: [src/ships/modules.ts:245](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L245)

Non-negative falloff boundary parameter observed in-game.

***

### maximumBoundary?

> `readonly` `optional` **maximumBoundary?**: `number`

Defined in: [src/ships/modules.ts:243](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/modules.ts#L243)

Non-negative maximum boundary parameter observed in-game, when present.
