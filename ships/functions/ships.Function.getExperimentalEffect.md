[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / getExperimentalEffect

# Function: getExperimentalEffect()

> **getExperimentalEffect**(`experimentalEffectSymbol`): [`ExperimentalEffect`](../wiki/ships.Interface.ExperimentalEffect) \| `null`

Defined in: [src/ships/experimental-effects.ts:64](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/ships/experimental-effects.ts#L64)

Look up an experimental effect by its Frontier symbol, case-insensitively.

## Parameters

### experimentalEffectSymbol

`string`

The effect id, e.g. `"special_fsd_heavy"`. Leading/trailing
whitespace and case are ignored.

## Returns

[`ExperimentalEffect`](../wiki/ships.Interface.ExperimentalEffect) \| `null`

The effect record — its display `name`, modifier contributions, optional
`damageDistribution`, and optional qualitative description — or `null` if unknown.

## Throws

If `experimentalEffectSymbol` is present and not a string. A nullish
`experimentalEffectSymbol` is a miss, answered the way an unrecognised one is.

## Example

```ts
import { getExperimentalEffect } from '@elite-dangerous-almanac/core/ships/experimental-effects';

const effect = getExperimentalEffect('special_fsd_heavy');
effect?.name;      // -> 'Mass Manager'
effect?.modifiers; // -> [{ label: 'Integrity', ... }, ...]
```
