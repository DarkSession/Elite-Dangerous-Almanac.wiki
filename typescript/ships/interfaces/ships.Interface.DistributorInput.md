[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / DistributorInput

# Interface: DistributorInput

Defined in: [src/ships/distributor.ts:23](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/distributor.ts#L23)

Everything [distributorMetrics](../wiki/ships.Function.distributorMetrics) needs about one power distributor.

## Properties

### enginesCapacity

> `readonly` **enginesCapacity**: `number`

Defined in: [src/ships/distributor.ts:29](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/distributor.ts#L29)

ENG-capacitor capacity, in megajoules — finite and non-negative.

***

### enginesPips?

> `readonly` `optional` **enginesPips?**: `number`

Defined in: [src/ships/distributor.ts:39](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/distributor.ts#L39)

Pips assigned to ENG, in `[0, 4]`. Fractional pips are accepted; defaults to `4`.

***

### enginesRecharge

> `readonly` **enginesRecharge**: `number`

Defined in: [src/ships/distributor.ts:31](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/distributor.ts#L31)

Four-ENG-pip recharge rate, in megajoules per second — finite and non-negative.

***

### systemsCapacity

> `readonly` **systemsCapacity**: `number`

Defined in: [src/ships/distributor.ts:25](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/distributor.ts#L25)

SYS-capacitor capacity, in megajoules — finite and non-negative.

***

### systemsPips?

> `readonly` `optional` **systemsPips?**: `number`

Defined in: [src/ships/distributor.ts:37](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/distributor.ts#L37)

Pips assigned to SYS, in `[0, 4]`. Fractional pips are accepted; defaults to `4`.

***

### systemsRecharge

> `readonly` **systemsRecharge**: `number`

Defined in: [src/ships/distributor.ts:27](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/distributor.ts#L27)

Four-SYS-pip recharge rate, in megajoules per second — finite and non-negative.

***

### weaponsCapacity

> `readonly` **weaponsCapacity**: `number`

Defined in: [src/ships/distributor.ts:33](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/distributor.ts#L33)

WEP-capacitor capacity, in megajoules — finite and non-negative.

***

### weaponsPips?

> `readonly` `optional` **weaponsPips?**: `number`

Defined in: [src/ships/distributor.ts:41](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/distributor.ts#L41)

Pips assigned to WEP, in `[0, 4]`. Fractional pips are accepted; defaults to `4`.

***

### weaponsRecharge

> `readonly` **weaponsRecharge**: `number`

Defined in: [src/ships/distributor.ts:35](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/distributor.ts#L35)

Four-WEP-pip recharge rate, in megajoules per second — finite and non-negative.
