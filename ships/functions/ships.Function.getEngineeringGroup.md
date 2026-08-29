[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / getEngineeringGroup

# Function: getEngineeringGroup()

> **getEngineeringGroup**(`symbol`): [`EngineeringGroupId`](../wiki/ships.TypeAlias.EngineeringGroupId) \| `null`

Defined in: [src/ships/engineering-options.ts:210](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/39cd92ffb8c1f89a4dc04a43c523093f0cd4af98/typescript/src/ships/engineering-options.ts#L210)

The group id a module is engineered as, or `null` when this catalogue does not group
it.

`null` means **"this stock module has no ordinary engineering menu"**. For 188 of the
194 ungrouped modules that is the same as "has no engineering route". Six instead
retain Mercenary upgrade routes: the Enzyme Missile Rack, fixed Mining Laser and Abrasion
Blaster, size-5 and size-6 cargo racks, and size-5 class-2 Module Reinforcement Package
have no stock menu while their qualifying Mercenary articles retain bespoke upgrade routes.
The build corpus also contains an unsupported declaration on the Mk II Plasma Shock
Accelerator, which upstream denies every blueprint.

## Parameters

### symbol

`string`

A module symbol, e.g. `"Hpt_BeamLaser_Fixed_Small"`.
Leading/trailing whitespace and case are ignored.

## Returns

[`EngineeringGroupId`](../wiki/ships.TypeAlias.EngineeringGroupId) \| `null`

The group id, or `null` when the module is not in the catalogue.

## Throws

If `symbol` is present and not a string. A nullish
`symbol` is a miss, answered the way an unrecognised one is.

## Example

```ts
import { getEngineeringGroup } from '@elite-dangerous-almanac/core/ships/engineering-options';

getEngineeringGroup('Hpt_BeamLaser_Fixed_Small'); // -> 'beamLasers'
getEngineeringGroup('Int_CargoRack_Size2_Class1'); // -> null

// Not listed — no registry gives a fuel tank a blueprint.
getEngineeringGroup('Int_FuelTank_Size3_Class3'); // -> null
```
