[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / BlueprintModuleEngineering

# Interface: BlueprintModuleEngineering

Defined in: [src/ships/slef.ts:80](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/slef.ts#L80)

A graded engineering identity and its fitted state.

`BlueprintName` may name a craftable recipe or a fixed pre-engineered identity such
as a grade-5 festive launcher. `Level` and `Quality` identify the stated grade and
quality; `Modifiers` may be absent because SLEF permits a compact identity-only block.

## Properties

### BlueprintName

> `readonly` **BlueprintName**: `string`

Defined in: [src/ships/slef.ts:82](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/slef.ts#L82)

The blueprint's journal name, e.g. `"FSD_LongRange"`.

***

### ExperimentalEffect?

> `readonly` `optional` **ExperimentalEffect?**: `string`

Defined in: [src/ships/slef.ts:88](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/slef.ts#L88)

The experimental effect's journal name, when one is applied.

***

### ExperimentalEffect\_Localised?

> `readonly` `optional` **ExperimentalEffect\_Localised?**: `string`

Defined in: [src/ships/slef.ts:90](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/slef.ts#L90)

The experimental effect's display name, when present.

***

### Level

> `readonly` **Level**: `number`

Defined in: [src/ships/slef.ts:84](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/slef.ts#L84)

The blueprint grade, 1–5.

***

### Modifiers?

> `readonly` `optional` **Modifiers?**: readonly [`EngineeringModifier`](../wiki/ships.Interface.EngineeringModifier)[]

Defined in: [src/ships/slef.ts:108](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/slef.ts#L108)

Every stat this engineering changed.

#### Remarks

**Optional.** A journal `Loadout` event always writes it, but SLEF requires only
`BlueprintName`, `Level` and `Quality` — the specification's own example omits it —
so an export from another app may name the blueprint and its roll without spelling
out the resulting stats. Treat a missing array as "not stated", not as "nothing was
changed". [ShipLoadout.fromLoadout](../wiki/ships.Class.ShipLoadout#fromloadout) resolves what a missing array implies —
rolling the stated recipe, or fitting the catalogued article the identity can only
mean — so a build imported through it needs none of this. Working from the wire
shape directly, a craftable recipe is reconstructed with
[ShipLoadout.applyBlueprint](../wiki/ships.Class.ShipLoadout#applyblueprint), or rolled where it stands with
[ShipLoadout.completeEngineeringGrade](../wiki/ships.Class.ShipLoadout#completeengineeringgrade), which spells out a stated identity
at quality `1`; resolve a fixed identity through the pre-engineered catalogue and
fit it with [ShipLoadout.setPreEngineeredVariant](../wiki/ships.Class.ShipLoadout#setpreengineeredvariant).

***

### Quality

> `readonly` **Quality**: `number`

Defined in: [src/ships/slef.ts:86](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/slef.ts#L86)

The roll quality, 0–1.
