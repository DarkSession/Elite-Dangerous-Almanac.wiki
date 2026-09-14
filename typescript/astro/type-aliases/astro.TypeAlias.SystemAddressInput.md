[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / SystemAddressInput

# Type Alias: SystemAddressInput

> **SystemAddressInput** = `bigint` \| `number` \| `string`

Defined in: [src/astro/system-address-input.ts:29](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/362210e98b334cd7575d0734301c66c8bd2d17bd/typescript/src/astro/system-address-input.ts#L29)

A system address as a caller is likely to hold it.

- `bigint` — the canonical form, and what this library returns.
- `number` — a normally parsed journal event (`event.SystemAddress`). Accepted
  only when it is a non-negative safe integer, since a rounded address would
  silently identify the wrong system.
- `string` — a decimal address from persisted JSON, a URL or a database column.
