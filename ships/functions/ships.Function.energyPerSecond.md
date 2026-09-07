[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / energyPerSecond

# Function: energyPerSecond()

> **energyPerSecond**(`weapon`): `number`

Defined in: [src/ships/weapons.ts:410](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/ships/weapons.ts#L410)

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
