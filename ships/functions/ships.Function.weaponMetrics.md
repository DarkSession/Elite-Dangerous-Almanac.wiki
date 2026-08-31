[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / weaponMetrics

# Function: weaponMetrics()

> **weaponMetrics**(`weapon`): [`WeaponMetrics`](../wiki/ships.Interface.WeaponMetrics)

Defined in: [src/ships/weapons.ts:497](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6bfb9f530ceaf5a8e4c518c34e5a2057e781260f/typescript/src/ships/weapons.ts#L497)

Everything an outfitting screen shows about one weapon: DPS, sustained DPS, the
capacitor and heat cost of firing it, and the damage split by type.

## Parameters

### weapon

[`WeaponStats`](../wiki/ships.Interface.WeaponStats)

The weapon's stats, post-engineering. A catalogue record works as-is.

## Returns

[`WeaponMetrics`](../wiki/ships.Interface.WeaponMetrics)

The [WeaponMetrics](../wiki/ships.Interface.WeaponMetrics).

## Example

```ts
import { getModuleBySymbol } from '@elite-dangerous-almanac/core/ships/modules';
import { HARDPOINT_MODULES } from '@elite-dangerous-almanac/core/ships/modules-hardpoint';
import { weaponMetrics } from '@elite-dangerous-almanac/core/ships/weapons';

const beam = weaponMetrics(getModuleBySymbol('Hpt_BeamLaser_Fixed_Small', HARDPOINT_MODULES)!);
beam.continuous;                    // -> true
beam.damagePerSecond;               // -> 9.8 (its `damage` is already per second)
beam.damageByType.thermal;          // -> 9.8
```
