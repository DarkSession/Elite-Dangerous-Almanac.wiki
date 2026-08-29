[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / energyPerSecond

# Function: energyPerSecond()

> **energyPerSecond**(`weapon`): `number`

Defined in: [src/ships/weapons.ts:405](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/39cd92ffb8c1f89a4dc04a43c523093f0cd4af98/typescript/src/ships/weapons.ts#L405)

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
