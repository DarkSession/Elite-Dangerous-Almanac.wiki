[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / WeaponsCapacitorInput

# Interface: WeaponsCapacitorInput

Defined in: [src/ships/weapons-capacitor.ts:26](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/weapons-capacitor.ts#L26)

Everything [weaponsCapacitorMetrics](../wiki/ships.Function.weaponsCapacitorMetrics) needs about one firing load.

## Properties

### sustainedEnergyPerSecond

> `readonly` **sustainedEnergyPerSecond**: `number`

Defined in: [src/ships/weapons-capacitor.ts:32](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/weapons-capacitor.ts#L32)

Sustained weapons-capacitor draw, in megajoules per second — finite and non-negative.

***

### weaponsCapacity

> `readonly` **weaponsCapacity**: `number`

Defined in: [src/ships/weapons-capacitor.ts:28](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/weapons-capacitor.ts#L28)

WEP-capacitor capacity, in megajoules — finite and non-negative.

***

### weaponsPips?

> `readonly` `optional` **weaponsPips?**: `number`

Defined in: [src/ships/weapons-capacitor.ts:34](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/weapons-capacitor.ts#L34)

Pips assigned to WEP, in `[0, 4]`. Fractional pips are accepted; defaults to `4`.

***

### weaponsRecharge

> `readonly` **weaponsRecharge**: `number`

Defined in: [src/ships/weapons-capacitor.ts:30](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/weapons-capacitor.ts#L30)

Four-WEP-pip recharge rate, in megajoules per second — finite and non-negative.
