[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ShieldCapacitorOptions

# Interface: ShieldCapacitorOptions

Defined in: [src/ships/build-metrics.ts:136](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/build-metrics.ts#L136)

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

Defined in: [src/ships/build-metrics.ts:142](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/build-metrics.ts#L142)

Pips to the systems capacitor, `0`–`4`. Defaults to `4` — a full SYS capacitor,
the condition the game's own panel quotes. Pass `0` for the bare shield, whose
effective figures then equal [BuildMetrics.shieldMetricsResult](../wiki/ships.Class.BuildMetrics#shieldmetricsresult).
