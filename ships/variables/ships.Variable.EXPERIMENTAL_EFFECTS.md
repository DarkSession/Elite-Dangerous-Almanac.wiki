[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / EXPERIMENTAL\_EFFECTS

# Variable: EXPERIMENTAL\_EFFECTS

> `const` **EXPERIMENTAL\_EFFECTS**: `Readonly`\<`Record`\<`string`, [`ExperimentalEffect`](../wiki/ships.Interface.ExperimentalEffect)\>\>

Defined in: [src/ships/experimental-effects.ts:42](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/ships/experimental-effects.ts#L42)

Every experimental effect, keyed by Frontier symbol (e.g. `"special_fsd_heavy"`).
Each carries its `modifiers` (stat contributions), optional damage conversion, and
optional qualitative description.

## Example

```ts
import { EXPERIMENTAL_EFFECTS } from '@elite-dangerous-almanac/core/ships/experimental-effects';

EXPERIMENTAL_EFFECTS['special_fsd_heavy']?.modifiers;
// -> [{ label: 'Integrity', ... }, { label: 'FSDOptimalMass', ... }]
```
