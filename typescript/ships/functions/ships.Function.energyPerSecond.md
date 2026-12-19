[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / energyPerSecond

# Function: energyPerSecond()

> **energyPerSecond**(`weapon`): `number`

Defined in: [src/ships/weapons.ts:416](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/weapons.ts#L416)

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
