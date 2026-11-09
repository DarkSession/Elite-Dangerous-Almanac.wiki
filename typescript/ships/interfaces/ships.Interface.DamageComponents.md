[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / DamageComponents

# Interface: DamageComponents

Defined in: [src/ships/modules.ts:206](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/modules.ts#L206)

Exact damage amounts carried by one round, or one second of continuous fire.

## Remarks

Every amount is non-negative. Kinetic, thermal, explosive, caustic, absolute and all
`unclassified` entries sum to the module's conventional [OutfittingModule.damage](../wiki/ships.Interface.OutfittingModule#damage).
`antiXeno` overlays that conventional amount and is not added to it. The exact amounts
are authoritative when present; [DamageDistribution](../wiki/ships.Interface.DamageDistribution) remains the compatible
fractional projection.

## Example

```ts
import type { DamageComponents } from '@elite-dangerous-almanac/core/ships/modules';

const components: DamageComponents = { explosive: 27, antiXeno: 43 };
```

## Properties

### absolute?

> `readonly` `optional` **absolute?**: `number`

Defined in: [src/ships/modules.ts:216](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/modules.ts#L216)

Non-negative absolute damage, which no resistance reduces.

***

### antiXeno?

> `readonly` `optional` **antiXeno?**: `number`

Defined in: [src/ships/modules.ts:218](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/modules.ts#L218)

Non-negative damage effective against Thargoid targets, overlaid on conventional damage.

***

### caustic?

> `readonly` `optional` **caustic?**: `number`

Defined in: [src/ships/modules.ts:214](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/modules.ts#L214)

Non-negative caustic damage.

***

### explosive?

> `readonly` `optional` **explosive?**: `number`

Defined in: [src/ships/modules.ts:212](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/modules.ts#L212)

Non-negative explosive damage.

***

### kinetic?

> `readonly` `optional` **kinetic?**: `number`

Defined in: [src/ships/modules.ts:208](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/modules.ts#L208)

Non-negative kinetic damage.

***

### thermal?

> `readonly` `optional` **thermal?**: `number`

Defined in: [src/ships/modules.ts:210](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/modules.ts#L210)

Non-negative thermal damage.

***

### unclassified?

> `readonly` `optional` **unclassified?**: readonly `number`[]

Defined in: [src/ships/modules.ts:220](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/modules.ts#L220)

Non-negative damage amounts unclassified by in-game verification.
