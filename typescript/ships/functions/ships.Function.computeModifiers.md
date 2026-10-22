[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / computeModifiers

# Function: computeModifiers()

> **computeModifiers**(`base`, `grade`, `quality?`, `experimental?`): [`EngineeringModifier`](../wiki/ships.Interface.EngineeringModifier)[]

Defined in: [src/ships/engineering.ts:216](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/typescript/src/ships/engineering.ts#L216)

Compute the primitive stat modifiers a blueprint (and optional experimental effect)
produces on a set of base stats.

## Parameters

### base

`Readonly`\<`Record`\<`string`, `number`\>\>

The module's base stat values, keyed by journal Modifier Label (only
the labels present here can be modified — a contribution to an absent stat is
skipped). Two labels are also *read* without being modified: `Range` resolves Long
Range's falloff flag, and `BurstSize` rounds an engineered clip to whole bursts, so a
partial `base` gets a plain round-up on a weapon that fires in bursts.

### grade

[`BlueprintGrade`](../wiki/ships.Interface.BlueprintGrade) \| readonly [`BlueprintFeature`](../wiki/ships.Interface.BlueprintFeature)[]

A complete blueprint grade (from [getBlueprintGrade](../wiki/ships.Function.getBlueprintGrade)). A raw
feature list is also accepted for callers synthesising modifiers without a catalogue
record.

### quality?

`number` = `1`

The engineering system's shared quality roll, `0`–`1`. Defaults
to `1` (best roll). Legacy-engineered modules advanced each attribute independently and
cannot be reconstructed from their single reported quality; import their journal-stated
modifiers instead.

### experimental?

[`ExperimentalEffect`](../wiki/ships.Interface.ExperimentalEffect) \| readonly [`ExperimentalContribution`](../wiki/ships.Interface.ExperimentalContribution)[]

A complete experimental effect (from
[getExperimentalEffect](../wiki/ships.Function.getExperimentalEffect)), if any. A raw contribution list is also accepted for
callers synthesising effects without a catalogue record.

## Returns

[`EngineeringModifier`](../wiki/ships.Interface.EngineeringModifier)[]

One [EngineeringModifier](../wiki/ships.Interface.EngineeringModifier) per modified catalogue label. Numeric stats
carry the computed `Value` and `OriginalValue`; a granted capability carries
`ValueStr`. Recipe-only labels such as `BurstInterval` are deliberately preserved;
journal serialization derives the labels Frontier exposes from these results.

## Throws

If `quality` is not a finite number in `[0, 1]`.
