[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / getExperimentalsForModule

# Function: getExperimentalsForModule()

> **getExperimentalsForModule**(`symbol`): readonly `string`[]

Defined in: [src/ships/engineering-options.ts:301](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1ae5d4fd8bcfd0b69c419a2e2d9eb92d351c4ff4/typescript/src/ships/engineering-options.ts#L301)

Every experimental effect in a stock module's ordinary menu — its group's list, minus
the effects that particular module is excluded from.

Most modules take their whole group's list, but 23 are exceptions: 13 Multi-cannons
cannot take Phasing Sequence, six dumbfire racks cannot take Drag Munitions, and four
missile racks are short of Penetrator Munitions or FSD Interrupt. Those are applied
here, so the result is the exact set for this module.

**An empty array is the common answer, and it usually means "blueprints only".** 368
of the 1000 grouped modules have no experimental slot; all sit in the 27 of 48 groups
that offer none — life support, sensors, the limpet controllers, the utility scanners,
and every Guardian group, weapons and modules alike. An ungrouped module answers empty
too; [getEngineeringGroup](../wiki/ships.Function.getEngineeringGroup) tells the two apart.

## Parameters

### symbol

`string`

A module symbol. Leading/trailing whitespace and case are ignored.

## Returns

readonly `string`[]

Experimental-effect ids. Join to `EXPERIMENTAL_EFFECTS`.

## Throws

If `symbol` is present and not a string. A nullish
`symbol` is a miss, answered the way an unrecognised one is.

## Example

```ts
import { getExperimentalsForModule } from '@elite-dangerous-almanac/core/ships/engineering-options';

getExperimentalsForModule('Hpt_MultiCannon_Fixed_Medium').length; // -> 12

// The small Multi-cannon is one effect short — no Phasing Sequence.
getExperimentalsForModule('Hpt_MultiCannon_Fixed_Small').length; // -> 11

// The stock Abrasion Blaster has no ordinary engineering menu.
getExperimentalsForModule('Hpt_Mining_AbrBlstr_Fixed_Small'); // -> []
```
