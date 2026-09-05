[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / getPreEngineeredStats

# Function: getPreEngineeredStats()

> **getPreEngineeredStats**(`variant`): [`OutfittingModule`](../wiki/ships.Interface.OutfittingModule) \| `null`

Defined in: [src/ships/pre-engineered-stats.ts:440](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/2eb584a5d7277eefab1452d550314f5721db5f55/typescript/src/ships/pre-engineered-stats.ts#L440)

A pre-engineered variant resolved into a module record you can fit.

Returns the base module's catalogue record with every stat the variant modifies — and
that the catalogue carries — replaced by its engineered value. `symbol`, `name`,
`class`, `rating` and `cost` are the base module's throughout: a pre-engineered
variant is the same article with different numbers, not a different module. A final
variant also carries `engineeringLocked: true`, so fitting the resolved article keeps
that restriction.
Exact damage components scale with an engineered `damage` value so their proportions
and the anti-xeno overlay remain coherent with the resolved scalar.

A variant with no stat block (every `mercenary` row) resolves to a copy of the base
record with only its baked experimental effect applied, which is the honest answer —
the effect is published, the grade-1 pre-engineering those arrive with is not, so the
catalogue does not guess at it.

`rateOfFire` follows a moved firing cycle even though no recipe names it: an article
whose burst interval, burst size or within-burst rate moves — by its own stat block or
by the experimental effect baked into it — resolves the rate those parts produce, and
it is the same figure [getPreEngineeredJournalModifiers](../wiki/ships.Function.getPreEngineeredJournalModifiers) states for the article.

## Parameters

### variant

[`PreEngineeredVariant`](../wiki/ships.Interface.PreEngineeredVariant)

A pre-engineered variant.

## Returns

[`OutfittingModule`](../wiki/ships.Interface.OutfittingModule) \| `null`

The resolved module record, or `null` when the variant's symbol is not in the
module catalogues. It is always a record of your own — never the shared catalogue
singleton — so you may adjust it before fitting it; its nested values are still the
catalogue's frozen ones, so replace them rather than write into them.

## Example

```ts
import { getModuleBySymbol } from '@elite-dangerous-almanac/core/ships/modules';
import { getPreEngineeredVariants } from '@elite-dangerous-almanac/core/ships/pre-engineered';
import { getPreEngineeredStats } from '@elite-dangerous-almanac/core/ships/pre-engineered-stats';

const shard = getPreEngineeredVariants('Hpt_Guardian_ShardCannon_Fixed_Medium')[0]!;
const stock = getModuleBySymbol(shard.symbol)!;
const fitted = getPreEngineeredStats(shard)!;
stock.mass;  // -> 4
fitted.mass; // -> 6  (the variant carries Mass +50%)
```
