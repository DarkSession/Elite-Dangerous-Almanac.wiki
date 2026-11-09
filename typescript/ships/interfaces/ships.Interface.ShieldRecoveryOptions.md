[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ShieldRecoveryOptions

# Interface: ShieldRecoveryOptions

Defined in: [src/ships/build-metrics.ts:151](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/build-metrics.ts#L151)

Optional SYS allocation for [BuildMetrics.shieldRecoveryResult](../wiki/ships.Class.BuildMetrics#shieldrecoveryresult).

## Remarks

See [ShieldCapacitorOptions](../wiki/ships.Interface.ShieldCapacitorOptions) for why recovery has an options type of its own.

## Properties

### systemsPips?

> `readonly` `optional` **systemsPips?**: `number`

Defined in: [src/ships/build-metrics.ts:156](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/build-metrics.ts#L156)

Pips to the systems capacitor, `0`–`4`, which feed the recovery. Defaults to `4`
— a full SYS capacitor, which is the condition the game reports recovery at.
