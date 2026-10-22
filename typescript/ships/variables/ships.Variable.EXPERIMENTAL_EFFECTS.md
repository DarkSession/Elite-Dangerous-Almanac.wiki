[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / EXPERIMENTAL\_EFFECTS

# Variable: EXPERIMENTAL\_EFFECTS

> `const` **EXPERIMENTAL\_EFFECTS**: `Readonly`\<`Record`\<`string`, [`ExperimentalEffect`](../wiki/ships.Interface.ExperimentalEffect)\>\>

Defined in: [src/ships/experimental-effects.ts:42](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/38fef6602abe7d56745b1f9ad33ab5d880dc5241/typescript/src/ships/experimental-effects.ts#L42)

Every experimental effect, keyed by Frontier symbol (e.g. `"special_fsd_heavy"`).
Each carries its `modifiers` (stat contributions), optional damage conversion, and
optional qualitative description.

## Example

```ts
import { EXPERIMENTAL_EFFECTS } from '@elite-dangerous-almanac/core/ships/experimental-effects';

EXPERIMENTAL_EFFECTS['special_fsd_heavy']?.modifiers;
// -> [{ label: 'Integrity', ... }, { label: 'FSDOptimalMass', ... }]
```
