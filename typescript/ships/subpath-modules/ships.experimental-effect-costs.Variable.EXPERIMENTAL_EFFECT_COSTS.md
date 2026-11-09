[@elite-dangerous-almanac/core](../wiki/modules) / [ships/experimental-effect-costs](../wiki/ships.experimental-effect-costs) / EXPERIMENTAL\_EFFECT\_COSTS

# Variable: EXPERIMENTAL\_EFFECT\_COSTS

> `const` **EXPERIMENTAL\_EFFECT\_COSTS**: `Readonly`\<`Record`\<`string`, readonly [`EngineeringMaterial`](../wiki/ships.Interface.EngineeringMaterial)[]\>\>

Defined in: [src/ships/experimental-effect-costs.ts:36](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/ships/experimental-effect-costs.ts#L36)

Every experimental effect's one-application material list, keyed by Frontier symbol.

## Remarks

Its ids exactly match `EXPERIMENTAL_EFFECTS` from `ships/experimental-effects`. The
catalogues are separate runtime payloads so a mechanics-only consumer pays for neither
material names nor counts.

## Example

```ts
import { EXPERIMENTAL_EFFECT_COSTS } from '@elite-dangerous-almanac/core/ships/experimental-effect-costs';

EXPERIMENTAL_EFFECT_COSTS['special_fsd_heavy'];
// -> [{ symbol: 'DisruptedWakeEchoes', name: 'Atypical Disrupted Wake Echoes', count: 5 }, ...]
```
