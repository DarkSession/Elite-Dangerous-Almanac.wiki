[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ammunitionCapacity

# Function: ammunitionCapacity()

> **ammunitionCapacity**(`stats`): [`AmmunitionCapacity`](../wiki/ships.Interface.AmmunitionCapacity) \| `null`

Defined in: [src/ships/ammunition.ts:108](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f5c38728404d47f9ee9d0b99fb6c4ff29af0cb8/typescript/src/ships/ammunition.ts#L108)

What a module holds when fully rearmed.

## Parameters

### stats

[`AmmunitionStats`](../wiki/ships.Interface.AmmunitionStats) \| `null` \| `undefined`

The module's stats. A catalogue record works as-is; pass a
post-engineering record (`FittedModule.effectiveStats`, `effectiveModule`) to get the
capacity a build actually flies with. Fifteen blueprints move one figure or both — High
Capacity, the chaff, heat-sink and point-defence capacity recipes among them — and three
experimental effects move the reserve: Corrosive Shell costs a fifth of it, and Plasma
Slug (in both its forms) empties it, because the weapon then reloads from ship fuel.

## Returns

[`AmmunitionCapacity`](../wiki/ships.Interface.AmmunitionCapacity) \| `null`

The [AmmunitionCapacity](../wiki/ships.Interface.AmmunitionCapacity), or `null` for a module that carries no
ammunition at all — the lasers, which state neither figure because they draw from the
weapons capacitor instead.

## Remarks

**Figures are reported as the stats give them.** When engineering is simulated, its
calculator makes both ammunition figures whole: a clip rounds up to a whole burst and a
reserve rounds to the nearest whole round. A small cannon under High Capacity at grade 3
therefore loads an 11-round clip and carries a 202-round reserve. A journal states the
engineered figures themselves, so imported values pass through untouched.

## Example

```ts
import { ammunitionCapacity } from '@elite-dangerous-almanac/core/ships/ammunition';
import { getModuleBySymbol } from '@elite-dangerous-almanac/core/ships/modules';
import { HARDPOINT_MODULES } from '@elite-dangerous-almanac/core/ships/modules-hardpoint';
import { UTILITY_MODULES } from '@elite-dangerous-almanac/core/ships/modules-utility';

ammunitionCapacity(getModuleBySymbol('Hpt_ChaffLauncher_Tiny', UTILITY_MODULES)!);
// -> { clipSize: 1, hopper: 10, total: 11, unlimited: false }

ammunitionCapacity(getModuleBySymbol('Hpt_BeamLaser_Fixed_Small', HARDPOINT_MODULES)!);
// -> null — a beam laser has no ammunition to count
```
