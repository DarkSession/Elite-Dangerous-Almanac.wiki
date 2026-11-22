[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ArmourInput

# Interface: ArmourInput

Defined in: [src/ships/armour.ts:82](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/armour.ts#L82)

Everything [armourMetrics](../wiki/ships.Function.armourMetrics) needs about a build.

## Properties

### baseArmour

> `readonly` **baseArmour**: `number`

Defined in: [src/ships/armour.ts:84](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/armour.ts#L84)

The hull's base armour (`Ship.baseArmour`), in hull points.

***

### bulkhead?

> `readonly` `optional` **bulkhead?**: [`BulkheadParams`](../wiki/ships.Interface.BulkheadParams) \| `null`

Defined in: [src/ships/armour.ts:94](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/armour.ts#L94)

The fitted bulkhead — an armour module's catalogue record works as-is.

#### Remarks

Absent means **no** bulkhead: no armour bonus and no resistances, so the hull
reports its bare `baseArmour`. No ship in the game flies like that;
`BuildMetrics.armourMetrics()` substitutes the hull's stock lightweight alloy
instead, and you should pass the hull's own armour record here to do the same.

***

### moduleReinforcements?

> `readonly` `optional` **moduleReinforcements?**: readonly [`ModuleReinforcementParams`](../wiki/ships.Interface.ModuleReinforcementParams)[]

Defined in: [src/ships/armour.ts:98](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/armour.ts#L98)

Each fitted, powered module reinforcement package. Defaults to none.

***

### reinforcements?

> `readonly` `optional` **reinforcements?**: readonly [`HullReinforcementParams`](../wiki/ships.Interface.HullReinforcementParams)[]

Defined in: [src/ships/armour.ts:96](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/armour.ts#L96)

Each fitted, powered hull reinforcement package. Defaults to none.
