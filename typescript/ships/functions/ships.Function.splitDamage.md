[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / splitDamage

# Function: splitDamage()

> **splitDamage**(`damage`, `distribution?`): [`DamageSplit`](../wiki/ships.Interface.DamageSplit)

Defined in: [src/ships/weapons.ts:306](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/typescript/src/ships/weapons.ts#L306)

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
