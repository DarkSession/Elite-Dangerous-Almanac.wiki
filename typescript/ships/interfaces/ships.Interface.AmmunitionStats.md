[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / AmmunitionStats

# Interface: AmmunitionStats

Defined in: [src/ships/ammunition.ts:34](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/ammunition.ts#L34)

The two stats an ammunition capacity is read from.

## Remarks

An [OutfittingModule](../wiki/ships.Interface.OutfittingModule) record satisfies this as-is, so a catalogue entry — or a
post-engineering record from `FittedModule.effectiveStats` — can be passed straight in.

## Properties

### ammoMaximum?

> `readonly` `optional` **ammoMaximum?**: `number`

Defined in: [src/ships/ammunition.ts:38](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/ammunition.ts#L38)

Reserve rounds behind the magazine. Absent means nothing limits them.

***

### clipSize?

> `readonly` `optional` **clipSize?**: `number`

Defined in: [src/ships/ammunition.ts:36](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/ammunition.ts#L36)

Rounds a full magazine holds. Absent on a module that never reloads.
