[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / EngineeringModifier

# Interface: EngineeringModifier

Defined in: [src/ships/slef.ts:60](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/slef.ts#L60)

One engineering modifier — how a blueprint changed a single stat.

## Remarks

`Value` is the post-engineering figure, `OriginalValue` the stock one. Some
modifiers carry a string (`ValueStr`) instead of a number — generated Anti-Guardian
Zone Resistance uses `"Active"`. **Do not trust `LessIsGood`** — Frontier is known to
set it wrongly for some stats; decide a stat's direction yourself.

## Properties

### Label

> `readonly` **Label**: `string`

Defined in: [src/ships/slef.ts:62](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/slef.ts#L62)

The stat's journal name, e.g. `"FSDOptimalMass"`, `"Mass"`, `"PowerDraw"`.

***

### LessIsGood?

> `readonly` `optional` **LessIsGood?**: `number`

Defined in: [src/ships/slef.ts:70](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/slef.ts#L70)

`1` if a lower value is better — unreliable; see the remark above.

***

### OriginalValue?

> `readonly` `optional` **OriginalValue?**: `number`

Defined in: [src/ships/slef.ts:66](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/slef.ts#L66)

The stock value before engineering, when the stat is numeric.

***

### Value?

> `readonly` `optional` **Value?**: `number`

Defined in: [src/ships/slef.ts:64](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/slef.ts#L64)

The modified value, when the stat is numeric.

***

### ValueStr?

> `readonly` `optional` **ValueStr?**: `string`

Defined in: [src/ships/slef.ts:68](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/slef.ts#L68)

A string-valued modifier's value (rare; used for non-numeric stats).
