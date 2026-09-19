[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / damagePerSecond

# Function: damagePerSecond()

> **damagePerSecond**(`weapon`): `number`

Defined in: [src/ships/weapons.ts:392](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/988a6011347c49cb89a0a42ffe9d9db1ef457adc/typescript/src/ships/weapons.ts#L392)

Damage per second while the trigger is held, reloads ignored.

## Parameters

### weapon

[`WeaponStats`](../wiki/ships.Interface.WeaponStats)

The weapon's stats.

## Returns

`number`

Damage per second. A continuous-fire weapon (no `rateOfFire`) reports its
`damage` unchanged, because that stat is already per second.
