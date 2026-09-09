[@elite-dangerous-almanac/core](../wiki/modules) / materials

# materials

Elite Dangerous materials — the ship-side engineering **materials** (raw,
manufactured and encoded, each with a grade and in-game line) and the on-foot
Odyssey **micro resources** (component, consumable, data and item, each a plain
symbol/name registry record).

Every lookup searches the whole registry by default — import the function and
call it:

```ts
import {
  getMaterialByName,
  materialsByGrade,
  materialsInCategory,
  getMicroResourceBySymbol,
  MaterialGrade,
} from '@elite-dangerous-almanac/core/materials';

getMaterialByName('iron')?.grade;               // -> MaterialGrade.VeryCommon
materialsByGrade(MaterialGrade.Rare)[0]?.name; // -> 'Yttrium'
materialsInCategory('raw')[0]?.name;           // -> 'Carbon'
getMicroResourceBySymbol('graphene')?.name;     // -> 'Graphene'
```

The by-key lookups also take an optional trailing argument to **narrow** the search
to a subset — one category's catalogue, or an array you have filtered yourself. It
must be one of the exported catalogues *by reference*; `ALL_MATERIALS` (or omitting
it) is the one that answers from an index rather than a scan:

```ts
import { getMaterialByName } from '@elite-dangerous-almanac/core/materials';
import { RAW_MATERIALS } from '@elite-dangerous-almanac/core/materials/materials-raw';

getMaterialByName('imperial shielding', RAW_MATERIALS); // -> null; it is manufactured
```

A lookup that returns an array takes no catalogue — narrow its result, or the subset
you already imported, with `.filter()`:

```ts
import { MaterialGrade } from '@elite-dangerous-almanac/core/materials';
import { RAW_MATERIALS } from '@elite-dangerous-almanac/core/materials/materials-raw';

RAW_MATERIALS.filter((m) => m.grade === MaterialGrade.Rare).map((m) => m.name);
// -> ['Yttrium', 'Selenium', 'Antimony', 'Tellurium', 'Technetium', 'Polonium', 'Ruthenium']
```

## Enumerations

- [MaterialGrade](../wiki/materials.Enumeration.MaterialGrade)
- [MaterialLine](../wiki/materials.Enumeration.MaterialLine)

## Interfaces

- [Material](../wiki/materials.Interface.Material)
- [MicroResource](../wiki/materials.Interface.MicroResource)

## Type Aliases

- [MaterialCategory](../wiki/materials.TypeAlias.MaterialCategory)
- [MicroResourceCategory](../wiki/materials.TypeAlias.MicroResourceCategory)

## Variables

- [ALL\_MATERIALS](../wiki/materials.Variable.ALL_MATERIALS)
- [ALL\_MICRO\_RESOURCES](../wiki/materials.Variable.ALL_MICRO_RESOURCES)
- [COMPONENT\_MICRO\_RESOURCES](../wiki/materials.Variable.COMPONENT_MICRO_RESOURCES)
- [CONSUMABLE\_MICRO\_RESOURCES](../wiki/materials.Variable.CONSUMABLE_MICRO_RESOURCES)
- [DATA\_MICRO\_RESOURCES](../wiki/materials.Variable.DATA_MICRO_RESOURCES)
- [ENCODED\_MATERIALS](../wiki/materials.Variable.ENCODED_MATERIALS)
- [ITEM\_MICRO\_RESOURCES](../wiki/materials.Variable.ITEM_MICRO_RESOURCES)
- [MANUFACTURED\_MATERIALS](../wiki/materials.Variable.MANUFACTURED_MATERIALS)
- [RAW\_MATERIALS](../wiki/materials.Variable.RAW_MATERIALS)

## Functions

- [getMaterialByElementSymbol](../wiki/materials.Function.getMaterialByElementSymbol)
- [getMaterialByName](../wiki/materials.Function.getMaterialByName)
- [getMaterialBySymbol](../wiki/materials.Function.getMaterialBySymbol)
- [getMicroResourceByName](../wiki/materials.Function.getMicroResourceByName)
- [getMicroResourceBySymbol](../wiki/materials.Function.getMicroResourceBySymbol)
- [materialsByGrade](../wiki/materials.Function.materialsByGrade)
- [materialsInCategory](../wiki/materials.Function.materialsInCategory)
- [materialsInLine](../wiki/materials.Function.materialsInLine)
- [microResourcesInCategory](../wiki/materials.Function.microResourcesInCategory)
