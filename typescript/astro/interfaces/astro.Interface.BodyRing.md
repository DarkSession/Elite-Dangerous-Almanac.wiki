[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / BodyRing

# Interface: BodyRing

Defined in: [src/astro/body-scan.ts:54](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/astro/body-scan.ts#L54)

One ring or belt around a body, as one entry of [BodyProperties.Rings](../wiki/astro.Interface.BodyProperties#rings).

## Remarks

The same shape covers a planet's rings and a star's asteroid belts; `Name` tells them
apart, ending in `" A Ring"` or `" A Belt"`. Radii are **metres** from the body's
centre, and `MassMT` is **megatonnes** — the one mass in this module that is neither
solar nor Earth masses.

## Properties

### InnerRad

> `readonly` **InnerRad**: `number`

Defined in: [src/astro/body-scan.ts:69](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/astro/body-scan.ts#L69)

Inner radius, in metres from the body's centre.

***

### MassMT

> `readonly` **MassMT**: `number`

Defined in: [src/astro/body-scan.ts:67](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/astro/body-scan.ts#L67)

The ring's total mass, in megatonnes.

***

### Name

> `readonly` **Name**: `string`

Defined in: [src/astro/body-scan.ts:56](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/astro/body-scan.ts#L56)

The ring's in-game name, e.g. `"Synuefe EN-H d11-96 A 1 A Ring"`.

***

### OuterRad

> `readonly` **OuterRad**: `number`

Defined in: [src/astro/body-scan.ts:71](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/astro/body-scan.ts#L71)

Outer radius, in metres from the body's centre.

***

### RingClass

> `readonly` **RingClass**: `string`

Defined in: [src/astro/body-scan.ts:65](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/astro/body-scan.ts#L65)

The ring's material class, as the game's internal token: `"eRingClass_Rocky"`,
`"eRingClass_Icy"`, `"eRingClass_MetalRich"` or `"eRingClass_Metalic"`.

#### Remarks

`"eRingClass_Metalic"` is spelt that way by the game. It is Frontier's token, not a
typo introduced here, and a consumer matching on the string must spell it likewise.
