[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ModuleEngineering

# Type Alias: ModuleEngineering

> **ModuleEngineering** = [`BlueprintModuleEngineering`](../wiki/ships.Interface.BlueprintModuleEngineering)

Defined in: [src/ships/slef.ts:121](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/b109b30aecbc40b708eafa608d2606e565c6f6ef/typescript/src/ships/slef.ts#L121)

The durable modification applied to one module.

## Remarks

A journal capture may also name `Engineer`, `EngineerID` and `BlueprintID`. They are
deliberately outside this shape: the engineer fields record who applied a modification,
while the numeric blueprint id is redundant with `BlueprintName`; none changes the fitted
module. [ShipLoadout.fromLoadout](../wiki/ships.Class.ShipLoadout#fromloadout) therefore drops them and subsequent loadout/SLEF
exports never write them.
