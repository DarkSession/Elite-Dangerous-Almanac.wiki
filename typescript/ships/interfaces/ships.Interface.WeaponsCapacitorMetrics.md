[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / WeaponsCapacitorMetrics

# Interface: WeaponsCapacitorMetrics

Defined in: [src/ships/weapons-capacitor.ts:45](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/weapons-capacitor.ts#L45)

Recharge, drain and endurance of one weapons capacitor.

## Remarks

Frozen — nested records and lists included — so a result can be held, cached and
shared without a defensive copy. Derive a changed figure with a spread rather than
by assigning into one.

## Properties

### capacity

> `readonly` **capacity**: `number`

Defined in: [src/ships/weapons-capacitor.ts:49](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/weapons-capacitor.ts#L49)

WEP-capacitor capacity, in megajoules.

***

### netDrainRate

> `readonly` **netDrainRate**: `number`

Defined in: [src/ships/weapons-capacitor.ts:55](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/weapons-capacitor.ts#L55)

Capacity lost per second after recharge, floored at `0`, in megajoules per second.

***

### rechargeRate

> `readonly` **rechargeRate**: `number`

Defined in: [src/ships/weapons-capacitor.ts:51](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/weapons-capacitor.ts#L51)

Actual recharge rate at [weaponsPips](#weaponspips), in megajoules per second.

***

### sustainedEnergyPerSecond

> `readonly` **sustainedEnergyPerSecond**: `number`

Defined in: [src/ships/weapons-capacitor.ts:53](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/weapons-capacitor.ts#L53)

Sustained draw across the firing weapons, in megajoules per second.

***

### timeToDrain

> `readonly` **timeToDrain**: `number`

Defined in: [src/ships/weapons-capacitor.ts:57](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/weapons-capacitor.ts#L57)

Seconds from full to empty, or `Infinity` when recharge keeps pace with draw.

***

### weaponsPips

> `readonly` **weaponsPips**: `number`

Defined in: [src/ships/weapons-capacitor.ts:47](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/weapons-capacitor.ts#L47)

Pips assigned to WEP for this result, in `[0, 4]`.
