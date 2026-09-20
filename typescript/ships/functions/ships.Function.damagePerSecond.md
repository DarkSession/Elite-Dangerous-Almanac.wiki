[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / damagePerSecond

# Function: damagePerSecond()

> **damagePerSecond**(`weapon`): `number`

Defined in: [src/ships/weapons.ts:392](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/weapons.ts#L392)

Damage per second while the trigger is held, reloads ignored.

## Parameters

### weapon

[`WeaponStats`](../wiki/ships.Interface.WeaponStats)

The weapon's stats.

## Returns

`number`

Damage per second. A continuous-fire weapon (no `rateOfFire`) reports its
`damage` unchanged, because that stat is already per second.
