[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / DamageComponents

# Interface: DamageComponents

Defined in: [src/ships/modules.ts:190](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/21222ea892c9e67017c1506c60a4f01e53bec7d2/typescript/src/ships/modules.ts#L190)

Exact damage amounts carried by one round, or one second of continuous fire.

## Remarks

Every amount is non-negative. Kinetic, thermal, explosive, absolute and all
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

Defined in: [src/ships/modules.ts:198](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/21222ea892c9e67017c1506c60a4f01e53bec7d2/typescript/src/ships/modules.ts#L198)

Non-negative absolute damage, which no resistance reduces.

***

### antiXeno?

> `readonly` `optional` **antiXeno?**: `number`

Defined in: [src/ships/modules.ts:200](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/21222ea892c9e67017c1506c60a4f01e53bec7d2/typescript/src/ships/modules.ts#L200)

Non-negative damage effective against Thargoid targets, overlaid on conventional damage.

***

### explosive?

> `readonly` `optional` **explosive?**: `number`

Defined in: [src/ships/modules.ts:196](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/21222ea892c9e67017c1506c60a4f01e53bec7d2/typescript/src/ships/modules.ts#L196)

Non-negative explosive damage.

***

### kinetic?

> `readonly` `optional` **kinetic?**: `number`

Defined in: [src/ships/modules.ts:192](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/21222ea892c9e67017c1506c60a4f01e53bec7d2/typescript/src/ships/modules.ts#L192)

Non-negative kinetic damage.

***

### thermal?

> `readonly` `optional` **thermal?**: `number`

Defined in: [src/ships/modules.ts:194](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/21222ea892c9e67017c1506c60a4f01e53bec7d2/typescript/src/ships/modules.ts#L194)

Non-negative thermal damage.

***

### unclassified?

> `readonly` `optional` **unclassified?**: readonly `number`[]

Defined in: [src/ships/modules.ts:202](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/21222ea892c9e67017c1506c60a4f01e53bec7d2/typescript/src/ships/modules.ts#L202)

Non-negative damage amounts unclassified by in-game verification.
