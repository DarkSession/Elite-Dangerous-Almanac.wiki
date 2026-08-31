[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ShieldRecoveryOptions

# Interface: ShieldRecoveryOptions

Defined in: [src/ships/build-metrics.ts:150](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/build-metrics.ts#L150)

Optional SYS allocation for [BuildMetrics.shieldRecoveryResult](../wiki/ships.Class.BuildMetrics#shieldrecoveryresult).

## Remarks

See [ShieldCapacitorOptions](../wiki/ships.Interface.ShieldCapacitorOptions) for why recovery has an options type of its own.

## Properties

### systemsPips?

> `readonly` `optional` **systemsPips?**: `number`

Defined in: [src/ships/build-metrics.ts:155](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/build-metrics.ts#L155)

Pips to the systems capacitor, `0`–`4`, which feed the recovery. Defaults to `4`
— a full SYS capacitor, which is the condition the game reports recovery at.
