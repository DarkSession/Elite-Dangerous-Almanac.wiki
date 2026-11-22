[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / LoadoutEvent

# Interface: LoadoutEvent

Defined in: [src/ships/slef.ts:171](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/slef.ts#L171)

A journal `Loadout` event — the `data` half of a SLEF entry.

## Remarks

Only `Ship` and `Modules` are strictly required by SLEF; every other field is
optional. Masses are in tonnes, ranges in light-years, values in credits.

`event`, `timestamp`, `ShipID`, `HullHealth` and `Hot` are deliberately outside the
durable loadout shape. They name the journal line, or describe the capture or the ship
instance/state, rather than its fit, so [ShipLoadout.fromLoadout](../wiki/ships.Class.ShipLoadout#fromloadout) drops them and
subsequent loadout/SLEF exports never write them. A tolerant parse still accepts an
input object carrying those keys.

## Properties

### CargoCapacity?

> `readonly` `optional` **CargoCapacity?**: `number`

Defined in: [src/ships/slef.ts:187](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/slef.ts#L187)

Cargo rack capacity, in tonnes.

***

### event?

> `readonly` `optional` **event?**: `string`

Defined in: [src/ships/slef.ts:173](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/slef.ts#L173)

`"Loadout"` when a journal line supplied it. Accepted on input, never written.

***

### FuelCapacity?

> `readonly` `optional` **FuelCapacity?**: `object`

Defined in: [src/ships/slef.ts:191](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/slef.ts#L191)

Fuel-tank capacities, in tonnes.

#### Main

> `readonly` **Main**: `number`

#### Reserve

> `readonly` **Reserve**: `number`

***

### HullValue?

> `readonly` `optional` **HullValue?**: `number`

Defined in: [src/ships/slef.ts:181](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/slef.ts#L181)

Hull cost in credits.

***

### MaxJumpRange?

> `readonly` `optional` **MaxJumpRange?**: `number`

Defined in: [src/ships/slef.ts:189](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/slef.ts#L189)

The exporter's own best single-jump range, in light-years.

***

### Modules

> `readonly` **Modules**: readonly [`LoadoutModule`](../wiki/ships.Interface.LoadoutModule)[]

Defined in: [src/ships/slef.ts:195](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/slef.ts#L195)

Every fitted module.

***

### ModulesValue?

> `readonly` `optional` **ModulesValue?**: `number`

Defined in: [src/ships/slef.ts:183](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/slef.ts#L183)

Fitted-modules cost in credits.

***

### Rebuy?

> `readonly` `optional` **Rebuy?**: `number`

Defined in: [src/ships/slef.ts:193](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/slef.ts#L193)

Insurance rebuy cost in credits.

***

### Ship

> `readonly` **Ship**: `string`

Defined in: [src/ships/slef.ts:175](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/slef.ts#L175)

The hull's internal id, e.g. `"explorer_nx"` (lower-cased).

***

### ShipIdent?

> `readonly` `optional` **ShipIdent?**: `string`

Defined in: [src/ships/slef.ts:179](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/slef.ts#L179)

The player-given ship ID plate.

***

### ShipName?

> `readonly` `optional` **ShipName?**: `string`

Defined in: [src/ships/slef.ts:177](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/slef.ts#L177)

The player-given ship name.

***

### UnladenMass?

> `readonly` `optional` **UnladenMass?**: `number`

Defined in: [src/ships/slef.ts:185](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/slef.ts#L185)

Hull + modules mass with an empty tank and no cargo, in tonnes.
