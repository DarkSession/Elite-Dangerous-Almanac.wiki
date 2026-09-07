[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / systemsResistance

# Function: systemsResistance()

> **systemsResistance**(`pips`): `number`

Defined in: [src/ships/resistances.ts:275](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/ships/resistances.ts#L275)

The extra shield resistance pips to SYS buy, on top of the generator and boosters.

## Parameters

### pips

`number`

Pips to the systems capacitor, `0`–`4`. Fractional pips are allowed —
the game's own curve is continuous.

## Returns

`number`

The resistance the pips add, as a fraction: `0` at no pips rising to `0.6`
(60%) at four, following `0.6 × (pips / 4) ^ 0.85`.

## Throws

If `pips` is not a finite number in `[0, 4]`.

## Remarks

This applies to **every** damage type including absolute, and multiplies with the
shield's own resistance rather than adding to it: incoming damage is scaled by
`(1 − shieldResistance) × (1 − sysResistance)`.

## Example

```ts
import { systemsResistance } from '@elite-dangerous-almanac/core/ships/resistances';

systemsResistance(0); // -> 0
systemsResistance(2); // -> 0.333
systemsResistance(4); // -> 0.6
```
