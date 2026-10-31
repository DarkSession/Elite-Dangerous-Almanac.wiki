[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / OUTFITTING\_FAMILIES

# Variable: OUTFITTING\_FAMILIES

> `const` **OUTFITTING\_FAMILIES**: `Readonly`\<`Record`\<[`OutfittingFamilyId`](../wiki/ships.TypeAlias.OutfittingFamilyId), `string`\>\>

Defined in: [src/ships/module-families.ts:129](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/module-families.ts#L129)

Every outfitting family's canonical English display name, keyed by id.

## Remarks

The names are Frontier's own outfitting category labels where the game publishes one,
and the Almanac's descriptive name for the families it does not. They are
canonical English, not localized UI text: use
`getOutfittingFamilyName` for a locale.

## Example

```ts
import { OUTFITTING_FAMILIES } from '@elite-dangerous-almanac/core/ships/module-families';

OUTFITTING_FAMILIES.shieldGenerators; // -> 'Shield Generators'
OUTFITTING_FAMILIES.armour; // -> 'Armour'
```
