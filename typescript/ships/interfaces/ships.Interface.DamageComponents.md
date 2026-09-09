[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / DamageComponents

# Interface: DamageComponents

Defined in: [src/ships/modules.ts:197](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f8688953701cab881780a8e9b82a34e98ec98fd/typescript/src/ships/modules.ts#L197)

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

Defined in: [src/ships/modules.ts:205](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f8688953701cab881780a8e9b82a34e98ec98fd/typescript/src/ships/modules.ts#L205)

Non-negative absolute damage, which no resistance reduces.

***

### antiXeno?

> `readonly` `optional` **antiXeno?**: `number`

Defined in: [src/ships/modules.ts:207](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f8688953701cab881780a8e9b82a34e98ec98fd/typescript/src/ships/modules.ts#L207)

Non-negative damage effective against Thargoid targets, overlaid on conventional damage.

***

### explosive?

> `readonly` `optional` **explosive?**: `number`

Defined in: [src/ships/modules.ts:203](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f8688953701cab881780a8e9b82a34e98ec98fd/typescript/src/ships/modules.ts#L203)

Non-negative explosive damage.

***

### kinetic?

> `readonly` `optional` **kinetic?**: `number`

Defined in: [src/ships/modules.ts:199](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f8688953701cab881780a8e9b82a34e98ec98fd/typescript/src/ships/modules.ts#L199)

Non-negative kinetic damage.

***

### thermal?

> `readonly` `optional` **thermal?**: `number`

Defined in: [src/ships/modules.ts:201](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f8688953701cab881780a8e9b82a34e98ec98fd/typescript/src/ships/modules.ts#L201)

Non-negative thermal damage.

***

### unclassified?

> `readonly` `optional` **unclassified?**: readonly `number`[]

Defined in: [src/ships/modules.ts:209](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f8688953701cab881780a8e9b82a34e98ec98fd/typescript/src/ships/modules.ts#L209)

Non-negative damage amounts unclassified by in-game verification.
