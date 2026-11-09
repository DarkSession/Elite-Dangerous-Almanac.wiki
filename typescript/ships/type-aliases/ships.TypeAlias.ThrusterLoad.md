[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ThrusterLoad

# Type Alias: ThrusterLoad

> **ThrusterLoad** = `"dry"` \| `"unladen"` \| `"laden"`

Defined in: [src/ships/loadout-validation.ts:50](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/ships/loadout-validation.ts#L50)

A load a thruster rating is read against, lightest first.

## Remarks

`dry` is the fit alone — hull plus modules, an empty tank and no cargo. `unladen`
adds a full main tank, and is the figure the game and every outfitting tool call a
ship's unladen mass; [ships!ShipLoadout.unladenMass](../wiki/ships.Class.ShipLoadout#unladenmass) is the `dry`
figure, because that is what a journal's `UnladenMass` states. `laden` adds a full
hold on top.

Failing at any of the three is an error: the game does not let a ship fit thrusters
rated below a load it can reach.
