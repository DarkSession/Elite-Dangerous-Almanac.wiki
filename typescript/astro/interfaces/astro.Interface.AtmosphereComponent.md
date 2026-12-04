[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / AtmosphereComponent

# Interface: AtmosphereComponent

Defined in: [src/astro/body-scan.ts:78](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/typescript/src/astro/body-scan.ts#L78)

One gas in a body's atmosphere, as one entry of
[BodyProperties.AtmosphereComposition](../wiki/astro.Interface.BodyProperties#atmospherecomposition).

## Properties

### Name

> `readonly` **Name**: `string`

Defined in: [src/astro/body-scan.ts:80](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/typescript/src/astro/body-scan.ts#L80)

The gas, as the game names it, e.g. `"Nitrogen"`, `"SulphurDioxide"`.

***

### Percent

> `readonly` **Percent**: `number`

Defined in: [src/astro/body-scan.ts:82](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/typescript/src/astro/body-scan.ts#L82)

Share of the atmosphere, as a **percentage** — `99.124542`, not `0.99124542`.
