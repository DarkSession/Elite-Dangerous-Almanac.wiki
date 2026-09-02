[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / DamageResistances

# Type Alias: DamageResistances

> **DamageResistances** = [`DamageTypeValues`](../wiki/ships.Interface.DamageTypeValues)

Defined in: [src/ships/resistances.ts:68](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1c02123e56d2a07309757893336a1c243e6a4a19/typescript/src/ships/resistances.ts#L68)

The four resistances a build carries, each the **fraction** of that damage type
removed: `0.4` is 40% resisted, and a negative value is a weakness. Values run in
`(-∞, 1]`.
