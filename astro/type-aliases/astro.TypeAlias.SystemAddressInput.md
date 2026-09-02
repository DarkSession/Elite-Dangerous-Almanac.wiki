[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / SystemAddressInput

# Type Alias: SystemAddressInput

> **SystemAddressInput** = `bigint` \| `number` \| `string`

Defined in: [src/astro/system-address-input.ts:29](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/astro/system-address-input.ts#L29)

A system address as a caller is likely to hold it.

- `bigint` — the canonical form, and what this library returns.
- `number` — a normally parsed journal event (`event.SystemAddress`). Accepted
  only when it is a non-negative safe integer, since a rounded address would
  silently identify the wrong system.
- `string` — a decimal address from persisted JSON, a URL or a database column.
