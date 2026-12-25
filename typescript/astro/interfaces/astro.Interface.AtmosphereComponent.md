[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / AtmosphereComponent

# Interface: AtmosphereComponent

Defined in: [src/astro/body-scan.ts:78](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/astro/body-scan.ts#L78)

One gas in a body's atmosphere, as one entry of
[BodyProperties.AtmosphereComposition](../wiki/astro.Interface.BodyProperties#atmospherecomposition).

## Properties

### Name

> `readonly` **Name**: `string`

Defined in: [src/astro/body-scan.ts:80](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/astro/body-scan.ts#L80)

The gas, as the game names it, e.g. `"Nitrogen"`, `"SulphurDioxide"`.

***

### Percent

> `readonly` **Percent**: `number`

Defined in: [src/astro/body-scan.ts:82](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/astro/body-scan.ts#L82)

Share of the atmosphere, as a **percentage** — `99.124542`, not `0.99124542`.
