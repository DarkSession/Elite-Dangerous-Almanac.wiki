[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / energyPerSecond

# Function: energyPerSecond()

> **energyPerSecond**(`weapon`): `number`

Defined in: [src/ships/weapons.ts:410](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/21222ea892c9e67017c1506c60a4f01e53bec7d2/typescript/src/ships/weapons.ts#L410)

Weapons-capacitor draw per second, in megawatts.

## Parameters

### weapon

[`WeaponStats`](../wiki/ships.Interface.WeaponStats)

The weapon's stats.

## Returns

`number`

Capacitor draw per second, reloads ignored. For firing endurance, use
[weaponsCapacitorMetrics](../wiki/ships.Function.weaponsCapacitorMetrics): it compares pip-scaled recharge with the sustained
draw after reloads rather than this burst rate.
