[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / DamageResistanceParams

# Interface: DamageResistanceParams

Defined in: [src/ships/resistances.ts:86](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/resistances.ts#L86)

The four resistances one **fitted module** contributes, each an optional fraction of
that damage type removed: `0.4` is 40% resisted, and a negative value is a weakness. A
field the record does not carry counts as `0` — no resistance and no weakness.

## Remarks

The four fittings that carry resistances inherit these fields rather than restating
them — [ShieldGeneratorParams](../wiki/ships.Interface.ShieldGeneratorParams), [ShieldBoosterParams](../wiki/ships.Interface.ShieldBoosterParams),
[BulkheadParams](../wiki/ships.Interface.BulkheadParams) and [HullReinforcementParams](../wiki/ships.Interface.HullReinforcementParams) — so an
[OutfittingModule](../wiki/ships.Interface.OutfittingModule) record, which spells them the same way, satisfies each of
them as it comes. A module reinforcement package carries none of these four: what it
absorbs is `moduleProtection`, one type-agnostic figure over module damage.

This is the *input* shape, one module at a time. [DamageResistances](../wiki/ships.TypeAlias.DamageResistances) is the
*output*: four required figures for a whole stack, keyed by bare damage type.

## Extended by

- [`ShieldGeneratorParams`](../wiki/ships.Interface.ShieldGeneratorParams)
- [`ShieldBoosterParams`](../wiki/ships.Interface.ShieldBoosterParams)
- [`BulkheadParams`](../wiki/ships.Interface.BulkheadParams)
- [`HullReinforcementParams`](../wiki/ships.Interface.HullReinforcementParams)

## Properties

### causticResistance?

> `readonly` `optional` **causticResistance?**: `number`

Defined in: [src/ships/resistances.ts:94](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/resistances.ts#L94)

Caustic resistance, as a fraction (negative is a weakness). Defaults to `0`.

***

### explosiveResistance?

> `readonly` `optional` **explosiveResistance?**: `number`

Defined in: [src/ships/resistances.ts:92](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/resistances.ts#L92)

Explosive resistance, as a fraction (negative is a weakness). Defaults to `0`.

***

### kineticResistance?

> `readonly` `optional` **kineticResistance?**: `number`

Defined in: [src/ships/resistances.ts:88](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/resistances.ts#L88)

Kinetic resistance, as a fraction (negative is a weakness). Defaults to `0`.

***

### thermalResistance?

> `readonly` `optional` **thermalResistance?**: `number`

Defined in: [src/ships/resistances.ts:90](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/resistances.ts#L90)

Thermal resistance, as a fraction (negative is a weakness). Defaults to `0`.
