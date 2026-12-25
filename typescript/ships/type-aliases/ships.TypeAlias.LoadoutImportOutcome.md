[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / LoadoutImportOutcome

# Type Alias: LoadoutImportOutcome

> **LoadoutImportOutcome** = \{ `action`: `"emptied"`; `slot`: `string`; `sourceSymbol`: `string`; \} \| \{ `action`: `"unfittable"`; `slot`: `string`; `sourceSymbol`: `string`; \} \| \{ `action`: `"defaulted"`; `replacementSymbol`: `string`; `slot`: `string`; `sourceSymbol`: `string` \| `null`; \} \| \{ `action`: `"unresolvedEngineering"`; `blueprintSymbol`: `string`; `slot`: `string`; `sourceSymbol`: `string`; \} \| \{ `action`: `"ambiguousEngineering"`; `blueprintSymbol`: `string`; `preEngineeredVariant`: [`PreEngineeredVariant`](../wiki/ships.Interface.PreEngineeredVariant); `slot`: `string`; `sourceSymbol`: `string`; \} \| \{ `action`: `"rerolledEngineering"`; `blueprintSymbol`: `string`; `slot`: `string`; `sourceSymbol`: `string`; \}

Defined in: [src/ships/loadout-import-outcome.ts:35](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/loadout-import-outcome.ts#L35)

A change made while normalizing a journal or SLEF loadout against the catalogues.

## Union Members

### Type Literal

\{ `action`: `"emptied"`; `slot`: `string`; `sourceSymbol`: `string`; \}

#### action

> `readonly` **action**: `"emptied"`

The unresolved module was removed because no stock replacement applies.

#### slot

> `readonly` **slot**: `string`

Exact slot spelling used by the imported build.

#### sourceSymbol

> `readonly` **sourceSymbol**: `string`

Unresolved module identity supplied by the source.

***

### Type Literal

\{ `action`: `"unfittable"`; `slot`: `string`; `sourceSymbol`: `string`; \}

#### action

> `readonly` **action**: `"unfittable"`

The module was removed because the game fits it to no mount, although the
catalogue resolves it. The Kill Warrant Scanners are the example.

#### slot

> `readonly` **slot**: `string`

Exact slot spelling used by the imported build.

#### sourceSymbol

> `readonly` **sourceSymbol**: `string`

The unfittable module identity supplied by the source.

***

### Type Literal

\{ `action`: `"defaulted"`; `replacementSymbol`: `string`; `slot`: `string`; `sourceSymbol`: `string` \| `null`; \}

#### action

> `readonly` **action**: `"defaulted"`

The hull's stock module was installed in a mount import keeps filled.

#### replacementSymbol

> `readonly` **replacementSymbol**: `string`

Stock module identity installed in the mount.

#### slot

> `readonly` **slot**: `string`

Exact slot spelling used by the normalized build.

#### sourceSymbol

> `readonly` **sourceSymbol**: `string` \| `null`

Source identity the mount refused, or `null` when the mount was absent.

***

### Type Literal

\{ `action`: `"unresolvedEngineering"`; `blueprintSymbol`: `string`; `slot`: `string`; `sourceSymbol`: `string`; \}

#### action

> `readonly` **action**: `"unresolvedEngineering"`

The source stated engineering with no `Modifiers`, and what it named could
not be rolled — an unknown or unoffered blueprint or experimental effect, a
grade or quality outside the recipe, or a base stat the catalogues do not
carry — so this module's figures are the unengineered ones.

#### blueprintSymbol

> `readonly` **blueprintSymbol**: `string`

Recipe the source named, in its own spelling.

#### slot

> `readonly` **slot**: `string`

Exact slot spelling used by the imported build.

#### sourceSymbol

> `readonly` **sourceSymbol**: `string`

Module identity the recipe was stated for.

***

### Type Literal

\{ `action`: `"ambiguousEngineering"`; `blueprintSymbol`: `string`; `preEngineeredVariant`: [`PreEngineeredVariant`](../wiki/ships.Interface.PreEngineeredVariant); `slot`: `string`; `sourceSymbol`: `string`; \}

#### action

> `readonly` **action**: `"ambiguousEngineering"`

The source stated a recipe and no `Modifiers`, and both readings of that
identity are legitimate: the module's own engineering menu offers the recipe,
*and* a catalogued fixed article carries the same blueprint at the same grade
and effect. The roll was fitted, because that is what nearly every such block
is; `preEngineeredVariant` is the article passed over.

#### blueprintSymbol

> `readonly` **blueprintSymbol**: `string`

Recipe the source named, in its own spelling.

#### preEngineeredVariant

> `readonly` **preEngineeredVariant**: [`PreEngineeredVariant`](../wiki/ships.Interface.PreEngineeredVariant)

The catalogued article the same block equally describes. Pass it to
[ShipLoadout.setPreEngineeredVariant](../wiki/ships.Class.ShipLoadout#setpreengineeredvariant) to take that reading instead.

#### slot

> `readonly` **slot**: `string`

Exact slot spelling used by the imported build.

#### sourceSymbol

> `readonly` **sourceSymbol**: `string`

Module identity the recipe was stated for.

***

### Type Literal

\{ `action`: `"rerolledEngineering"`; `blueprintSymbol`: `string`; `slot`: `string`; `sourceSymbol`: `string`; \}

#### action

> `readonly` **action**: `"rerolledEngineering"`

The source stated `Modifiers` that move no stat this module has — an empty
array, or labels the catalogues model nothing for — and identified no
catalogued article, so the module would have published unengineered figures
while reporting that it is engineered. The recipe stated beside them was
rolled at the stated grade and quality in their place, and the source's own
modifier block is gone from the build.

#### blueprintSymbol

> `readonly` **blueprintSymbol**: `string`

Recipe the source named, in its own spelling.

#### slot

> `readonly` **slot**: `string`

Exact slot spelling used by the imported build.

#### sourceSymbol

> `readonly` **sourceSymbol**: `string`

Module identity the recipe was stated for.

## Remarks

`ShipLoadout.fromLoadout` states the rules these outcomes report: a removable mount is
`emptied` of an article the catalogue cannot resolve, and loses an `unfittable` article
that the game fits to no mount (`OutfittingModule.unfittable`), while armour, a core internal,
the cargo hatch and the planetary approach suite are `defaulted` to the hull's stock
article whenever the source left none they can hold — with a `null` `sourceSymbol` when
the source named nothing there at all. A module whose source stated a recipe and no
`Modifiers` reports `unresolvedEngineering` when neither a craftable recipe nor a
catalogued article answers to what it named, because that module alone keeps the
figures of an unengineered one. A bought Mercenary article keeps its grade-1 figures instead:
https://github.com/Elite-Dangerous-Almanac/Almanac-Core/issues/102. Two further entries report a *reading* the
import chose rather than a change it made: `ambiguousEngineering` where an identity-only
block was rolled while a catalogued article answers to it just as well, and
`rerolledEngineering` where a stated modifier block moved nothing the module has and the
recipe beside it was rolled in its place.

## Example

```ts
import { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

const build = ShipLoadout.fromLoadout({
  Ship: 'SideWinder',
  Modules: [{ Slot: 'SmallHardpoint1', Item: 'FutureWeapon' }],
});

build.importOutcomes.find((outcome) => outcome.slot === 'SmallHardpoint1')?.action;
// -> 'emptied'
```
