[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ShieldCapacitorOptions

# Interface: ShieldCapacitorOptions

Defined in: [src/ships/build-metrics.ts:135](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/ships/build-metrics.ts#L135)

Optional SYS allocation for [BuildMetrics.shieldCapacitorMetricsResult](../wiki/ships.Class.BuildMetrics#shieldcapacitormetricsresult).

## Remarks

Its own type, rather than one shared with [ShieldRecoveryOptions](../wiki/ships.Interface.ShieldRecoveryOptions), because the
two answer different questions from the same allocation — resistance here, recharge
there — and each is free to document its own rule.
[BuildMetrics.shieldMetricsResult](../wiki/ships.Class.BuildMetrics#shieldmetricsresult) takes no allocation at all: the bare shield is
pip-free.

## Properties

### systemsPips?

> `readonly` `optional` **systemsPips?**: `number`

Defined in: [src/ships/build-metrics.ts:141](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/ships/build-metrics.ts#L141)

Pips to the systems capacitor, `0`–`4`. Defaults to `4` — a full SYS capacitor,
the condition the game's own panel quotes. Pass `0` for the bare shield, whose
effective figures then equal [BuildMetrics.shieldMetricsResult](../wiki/ships.Class.BuildMetrics#shieldmetricsresult).
