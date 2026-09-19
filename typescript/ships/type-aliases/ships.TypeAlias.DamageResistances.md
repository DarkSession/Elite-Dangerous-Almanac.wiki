[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / DamageResistances

# Type Alias: DamageResistances

> **DamageResistances** = [`DamageTypeValues`](../wiki/ships.Interface.DamageTypeValues)

Defined in: [src/ships/resistances.ts:68](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/988a6011347c49cb89a0a42ffe9d9db1ef457adc/typescript/src/ships/resistances.ts#L68)

The four resistances a build carries, each the **fraction** of that damage type
removed: `0.4` is 40% resisted, and a negative value is a weakness. Values run in
`(-∞, 1]`.
