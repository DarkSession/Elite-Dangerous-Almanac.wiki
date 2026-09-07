[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / applyPersonalModifiers

# Function: applyPersonalModifiers()

> **applyPersonalModifiers**(`stat`, `base`, `modifiers`): `number`

Defined in: [src/equipment/engineering.ts:103](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/equipment/engineering.ts#L103)

Apply every modifier for one stat to its base value.

A **resistance** is the exception, exactly as it is for ship engineering: the factor
multiplies the *damage taken*, so a resistance compounds on `1 − r`. Damage Resistance
is `×0.9` on damage taken, which turns a `0.5` resistance into `0.55` rather than
`0.45`. Any stat whose name ends in `Resistance` is treated this way.

## Parameters

### stat

`string`

Stat to apply, e.g. `"magazineSize"`. Modifiers naming another stat are
skipped, so a whole suit's or weapon's modifier list can be passed for each stat.

### base

`number`

The catalogue value before engineering.

### modifiers

readonly [`PersonalModifier`](../wiki/equipment.Interface.PersonalModifier)[]

Modifiers to fold in, in order.

## Returns

`number`

The modified value, rounded to six decimals to keep binary floating-point
noise out of a displayed stat.

## Throws

If `stat` is not a string or `base` is not a finite number.

## Example

```ts
import { applyPersonalModifiers } from '@elite-dangerous-almanac/core/equipment/engineering';
import { getPersonalModification } from '@elite-dangerous-almanac/core/equipment/modifications';

const clipSize = getPersonalModification('weapon_clipsize')?.modifiers ?? [];
applyPersonalModifiers('magazineSize', 45, clipSize); // -> 68
```
