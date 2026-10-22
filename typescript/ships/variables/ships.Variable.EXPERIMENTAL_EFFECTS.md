[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / EXPERIMENTAL\_EFFECTS

# Variable: EXPERIMENTAL\_EFFECTS

> `const` **EXPERIMENTAL\_EFFECTS**: `Readonly`\<`Record`\<`string`, [`ExperimentalEffect`](../wiki/ships.Interface.ExperimentalEffect)\>\>

Defined in: [src/ships/experimental-effects.ts:42](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/typescript/src/ships/experimental-effects.ts#L42)

Every experimental effect, keyed by Frontier symbol (e.g. `"special_fsd_heavy"`).
Each carries its `modifiers` (stat contributions), optional damage conversion, and
optional qualitative description.

## Example

```ts
import { EXPERIMENTAL_EFFECTS } from '@elite-dangerous-almanac/core/ships/experimental-effects';

EXPERIMENTAL_EFFECTS['special_fsd_heavy']?.modifiers;
// -> [{ label: 'Integrity', ... }, { label: 'FSDOptimalMass', ... }]
```
