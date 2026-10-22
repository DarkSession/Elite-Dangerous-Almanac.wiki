[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / damageFalloff

# Function: damageFalloff()

> **damageFalloff**(`weapon`, `metres`): `number`

Defined in: [src/ships/weapons.ts:449](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/weapons.ts#L449)

How much of a weapon's damage still lands at a given range.

## Parameters

### weapon

[`WeaponStats`](../wiki/ships.Interface.WeaponStats)

The weapon's stats.

### metres

`number`

The range to the target, in metres.

## Returns

`number`

A factor in `[0, 1]`: `1` inside the falloff range, tapering linearly to
`0` at maximum range and staying there beyond it. A weapon with no falloff data
reports `1` up to its maximum range. Projectile boundary parameters are deliberately
ignored: this function calculates attenuation, not projectile reach.

## Example

```ts
import { damageFalloff } from '@elite-dangerous-almanac/core/ships/weapons';

const mc = { maximumRange: 4000, falloffRange: 2000 };
damageFalloff(mc, 1500); // -> 1
damageFalloff(mc, 3000); // -> 0.5
damageFalloff(mc, 5000); // -> 0
```
