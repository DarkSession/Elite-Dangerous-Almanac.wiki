[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / BodyComposition

# Interface: BodyComposition

Defined in: [src/astro/body-scan.ts:111](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/astro/body-scan.ts#L111)

What a planet or moon is made of, as [BodyProperties.Composition](../wiki/astro.Interface.BodyProperties#composition).

## Remarks

Each share is a **fraction of 1**, not a percentage, and the three sum to 1. This is
the body's bulk composition; [BodyProperties.Materials](../wiki/astro.Interface.BodyProperties#materials) is the separate question
of what can be collected from its surface.

## Properties

### Ice

> `readonly` **Ice**: `number`

Defined in: [src/astro/body-scan.ts:113](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/astro/body-scan.ts#L113)

Ice share of the body, 0–1.

***

### Metal

> `readonly` **Metal**: `number`

Defined in: [src/astro/body-scan.ts:117](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/astro/body-scan.ts#L117)

Metal share of the body, 0–1.

***

### Rock

> `readonly` **Rock**: `number`

Defined in: [src/astro/body-scan.ts:115](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/astro/body-scan.ts#L115)

Rock share of the body, 0–1.
