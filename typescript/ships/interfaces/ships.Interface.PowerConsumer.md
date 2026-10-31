[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / PowerConsumer

# Interface: PowerConsumer

Defined in: [src/ships/power.ts:49](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/power.ts#L49)

One fitted module's claim on the power plant.

## Properties

### deployedOnly?

> `readonly` `optional` **deployedOnly?**: `boolean`

Defined in: [src/ships/power.ts:67](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/power.ts#L67)

`true` for a module that only draws while the hardpoints are deployed — every
weapon, and the utility fittings that are not
[always powered](../wiki/ships.Interface.OutfittingModule#alwayspowered). Defaults to `false`.

***

### draw

> `readonly` **draw**: `number`

Defined in: [src/ships/power.ts:51](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/power.ts#L51)

Power draw, in megawatts, post-engineering. Must be finite and non-negative.

***

### enabled?

> `readonly` `optional` **enabled?**: `boolean`

Defined in: [src/ships/power.ts:61](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/power.ts#L61)

Whether the module is switched on. Defaults to `true`; a module switched off draws nothing.

***

### label?

> `readonly` `optional` **label?**: `string`

Defined in: [src/ships/power.ts:69](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/power.ts#L69)

Optional label for the module, ignored by the maths.

***

### priority?

> `readonly` `optional` **priority?**: `number`

Defined in: [src/ships/power.ts:59](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/power.ts#L59)

Priority group, `1`–`5`, as the outfitting panel numbers them. Defaults to `1`.

#### Remarks

The journal's `Priority` field is **zero-based** — its `0` is this `1`. Values
outside `1`–`5` are clamped into range.

***

### symbol?

> `readonly` `optional` **symbol?**: `string`

Defined in: [src/ships/power.ts:71](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/power.ts#L71)

Optional module symbol retained in [PowerBudget.consumers](../wiki/ships.Interface.PowerBudget#consumers).
