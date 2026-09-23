[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ShieldCapacitorInput

# Interface: ShieldCapacitorInput

Defined in: [src/ships/shield-capacitor.ts:48](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/ships/shield-capacitor.ts#L48)

Everything [shieldCapacitorMetrics](../wiki/ships.Function.shieldCapacitorMetrics) needs about one raised shield.

## Properties

### resistances

> `readonly` **resistances**: [`DamageTypeValues`](../wiki/ships.Interface.DamageTypeValues)

Defined in: [src/ships/shield-capacitor.ts:58](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/ships/shield-capacitor.ts#L58)

The shield's own stacked resistances, pip-free — every one a finite fraction.
[ShieldMetrics.resistances](../wiki/ships.Interface.ShieldMetrics#resistances).

***

### strength

> `readonly` **strength**: `number`

Defined in: [src/ships/shield-capacitor.ts:53](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/ships/shield-capacitor.ts#L53)

The shield's total strength, in megajoules — finite and non-negative.
[ShieldMetrics.strength](../wiki/ships.Interface.ShieldMetrics#strength).

***

### systemsCapacity

> `readonly` **systemsCapacity**: `number`

Defined in: [src/ships/shield-capacitor.ts:60](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/ships/shield-capacitor.ts#L60)

SYS-capacitor capacity, in megajoules — finite and non-negative.

***

### systemsPips?

> `readonly` `optional` **systemsPips?**: `number`

Defined in: [src/ships/shield-capacitor.ts:64](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/ships/shield-capacitor.ts#L64)

Pips assigned to SYS, in `[0, 4]`. Fractional pips are accepted; defaults to `4`.

***

### systemsRecharge

> `readonly` **systemsRecharge**: `number`

Defined in: [src/ships/shield-capacitor.ts:62](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/ships/shield-capacitor.ts#L62)

Four-SYS-pip recharge rate, in megajoules per second — finite and non-negative.
