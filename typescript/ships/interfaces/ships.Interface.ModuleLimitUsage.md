[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ModuleLimitUsage

# Interface: ModuleLimitUsage

Defined in: [src/ships/module-limits.ts:42](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/module-limits.ts#L42)

One per-ship limit family's resolved allowance and fitted usage.

## Properties

### baseLimit

> `readonly` **baseLimit**: `number`

Defined in: [src/ships/module-limits.ts:46](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/module-limits.ts#L46)

Allowance before fitted increases.

***

### count

> `readonly` **count**: `number`

Defined in: [src/ships/module-limits.ts:52](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/module-limits.ts#L52)

Number of fitted modules consuming the allowance.

***

### excess

> `readonly` **excess**: `number`

Defined in: [src/ships/module-limits.ts:54](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/module-limits.ts#L54)

Number above the effective allowance, or `0` when within it.

***

### group

> `readonly` **group**: `"experimentalWeapon"`

Defined in: [src/ships/module-limits.ts:44](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/module-limits.ts#L44)

Stable limit-family id.

***

### increase

> `readonly` **increase**: `number`

Defined in: [src/ships/module-limits.ts:48](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/module-limits.ts#L48)

Sum of the increases granted by fitted modules.

***

### limit

> `readonly` **limit**: `number`

Defined in: [src/ships/module-limits.ts:50](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/module-limits.ts#L50)

Effective allowance: `baseLimit + increase`.
