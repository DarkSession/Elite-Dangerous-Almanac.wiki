[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / damagePerSecond

# Function: damagePerSecond()

> **damagePerSecond**(`weapon`): `number`

Defined in: [src/ships/weapons.ts:386](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/ships/weapons.ts#L386)

Damage per second while the trigger is held, reloads ignored.

## Parameters

### weapon

[`WeaponStats`](../wiki/ships.Interface.WeaponStats)

The weapon's stats.

## Returns

`number`

Damage per second. A continuous-fire weapon (no `rateOfFire`) reports its
`damage` unchanged, because that stat is already per second.
