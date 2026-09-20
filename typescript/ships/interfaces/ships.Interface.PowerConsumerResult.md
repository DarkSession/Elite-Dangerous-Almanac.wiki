[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / PowerConsumerResult

# Interface: PowerConsumerResult

Defined in: [src/ships/power.ts:75](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/power.ts#L75)

One power consumer as normalized for presentation and reconciliation.

## Properties

### deployedOnly

> `readonly` **deployedOnly**: `boolean`

Defined in: [src/ships/power.ts:87](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/power.ts#L87)

Whether it draws only with hardpoints deployed.

***

### draw

> `readonly` **draw**: `number`

Defined in: [src/ships/power.ts:81](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/power.ts#L81)

Post-engineering draw in megawatts.

***

### enabled

> `readonly` **enabled**: `boolean`

Defined in: [src/ships/power.ts:83](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/power.ts#L83)

Whether the module is switched on. Only enabled draws contribute to totals.

***

### label?

> `readonly` `optional` **label?**: `string`

Defined in: [src/ships/power.ts:77](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/power.ts#L77)

Caller label, normally the fitted module's exact journal slot key.

***

### priority

> `readonly` **priority**: `number`

Defined in: [src/ships/power.ts:85](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/power.ts#L85)

Effective outfitting-panel priority group, `1`–`5`.

***

### symbol?

> `readonly` `optional` **symbol?**: `string`

Defined in: [src/ships/power.ts:79](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/power.ts#L79)

Module symbol when the caller supplied one.
