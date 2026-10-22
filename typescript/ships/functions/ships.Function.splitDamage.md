[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / splitDamage

# Function: splitDamage()

> **splitDamage**(`damage`, `distribution?`): [`DamageSplit`](../wiki/ships.Interface.DamageSplit)

Defined in: [src/ships/weapons.ts:306](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/38fef6602abe7d56745b1f9ad33ab5d880dc5241/typescript/src/ships/weapons.ts#L306)

Split a per-second (or per-shot) damage figure by damage type.

## Parameters

### damage

`number`

The figure to split — DPS, sustained DPS, damage per shot, anything.

### distribution?

[`DamageDistribution`](../wiki/ships.Interface.DamageDistribution)

The weapon's damage distribution. Absent treats the whole
figure as absolute damage, which no resistance reduces.

## Returns

[`DamageSplit`](../wiki/ships.Interface.DamageSplit)

The share of `damage` in each type. `antiXeno` overlays conventional damage
rather than partitioning it; the other returned amounts sum back to `damage`.

## Example

```ts
import { splitDamage } from '@elite-dangerous-almanac/core/ships/weapons';

splitDamage(60, { kinetic: 1 / 3, thermal: 2 / 3 }); // -> { kinetic: 20, thermal: 40, ... }
```
