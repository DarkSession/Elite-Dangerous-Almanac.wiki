[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / weaponMetrics

# Function: weaponMetrics()

> **weaponMetrics**(`weapon`): [`WeaponMetrics`](../wiki/ships.Interface.WeaponMetrics)

Defined in: [src/ships/weapons.ts:503](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/weapons.ts#L503)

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
