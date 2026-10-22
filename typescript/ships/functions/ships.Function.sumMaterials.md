[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / sumMaterials

# Function: sumMaterials()

> **sumMaterials**(...`lists`): [`EngineeringMaterial`](../wiki/ships.Interface.EngineeringMaterial)[]

Defined in: [src/ships/engineering.ts:493](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/38fef6602abe7d56745b1f9ad33ab5d880dc5241/typescript/src/ships/engineering.ts#L493)

Combine several material lists into one, summing the counts of any material that
appears in more than one list (matched by `symbol`, case-insensitively). Use it to
fold a blueprint's cost together with an experimental effect's — the two data modules
stay decoupled, so pass in whichever lists you have:

## Parameters

### lists

...readonly (readonly [`EngineeringMaterial`](../wiki/ships.Interface.EngineeringMaterial)[])[]

The material lists to merge; each may be empty.

## Returns

[`EngineeringMaterial`](../wiki/ships.Interface.EngineeringMaterial)[]

One entry per distinct material, in first-seen order, with summed counts.

## Example

```ts
import { getBlueprintCost } from '@elite-dangerous-almanac/core/ships/blueprint-costs';
import { sumMaterials } from '@elite-dangerous-almanac/core/ships/engineering';
import { getExperimentalEffectCost } from '@elite-dangerous-almanac/core/ships/experimental-effect-costs';

sumMaterials(
  getBlueprintCost('FSD_LongRange', 5)!.materials,
  getExperimentalEffectCost('special_fsd_heavy')!,
);
```
