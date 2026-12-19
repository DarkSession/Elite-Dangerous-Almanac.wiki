[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ShieldCapacitorMetrics

# Interface: ShieldCapacitorMetrics

Defined in: [src/ships/shield-capacitor.ts:75](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/shield-capacitor.ts#L75)

What one SYS allocation is worth to a raised shield.

## Remarks

Frozen — nested records and lists included — so a result can be held, cached and
shared without a defensive copy. Derive a changed figure with a spread rather than
by assigning into one.

## Properties

### capacity

> `readonly` **capacity**: `number`

Defined in: [src/ships/shield-capacitor.ts:79](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/shield-capacitor.ts#L79)

SYS-capacitor capacity, in megajoules.

***

### effectiveHitPoints

> `readonly` **effectiveHitPoints**: [`DamageTypeValues`](../wiki/ships.Interface.DamageTypeValues)

Defined in: [src/ships/shield-capacitor.ts:102](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/shield-capacitor.ts#L102)

Effective hit points against each damage type, in megajoules, behind
[ShieldCapacitorMetrics.effectiveResistances](#effectiveresistances) — the raw damage of that type
the shield soaks at this allocation. `Infinity` where a resistance reaches 100%.

***

### effectiveResistances

> `readonly` **effectiveResistances**: [`DamageTypeValues`](../wiki/ships.Interface.DamageTypeValues)

Defined in: [src/ships/shield-capacitor.ts:96](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/shield-capacitor.ts#L96)

The shield's resistances with the pips folded in — the figures the game's own
panel shows while the allocation stands.

#### Remarks

Fractions rather than percentages, and **unrounded**. The pips multiply with the
shield's stack rather than adding to it, so these are
`1 − (1 − shieldResistance) × (1 − systemsResistance)` and not a sum.

***

### rechargeRate

> `readonly` **rechargeRate**: `number`

Defined in: [src/ships/shield-capacitor.ts:81](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/shield-capacitor.ts#L81)

Actual recharge rate at [systemsPips](#systemspips), in megajoules per second.

***

### systemsPips

> `readonly` **systemsPips**: `number`

Defined in: [src/ships/shield-capacitor.ts:77](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/shield-capacitor.ts#L77)

Pips assigned to SYS for this result, in `[0, 4]`.

***

### systemsResistance

> `readonly` **systemsResistance**: `number`

Defined in: [src/ships/shield-capacitor.ts:86](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/shield-capacitor.ts#L86)

The resistance the pips contribute on their own, as a fraction: `0` at no pips
rising to `0.6` at four. Unrounded, like every resistance here.
