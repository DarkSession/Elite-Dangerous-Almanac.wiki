[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ThrusterLoad

# Type Alias: ThrusterLoad

> **ThrusterLoad** = `"dry"` \| `"unladen"` \| `"laden"`

Defined in: [src/ships/loadout-validation.ts:50](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/0cb30388979723d5ff34b5c3d9d09b797ee6423e/typescript/src/ships/loadout-validation.ts#L50)

A load a thruster rating is read against, lightest first.

## Remarks

`dry` is the fit alone — hull plus modules, an empty tank and no cargo. `unladen`
adds a full main tank, and is the figure the game and every outfitting tool call a
ship's unladen mass; [ships!ShipLoadout.unladenMass](../wiki/ships.Class.ShipLoadout#unladenmass) is the `dry`
figure, because that is what a journal's `UnladenMass` states. `laden` adds a full
hold on top.

A ship cannot undock without fuel, so failing at `dry` or `unladen` is an error.
Failing only at `laden` is a warning: the hold is the one load a pilot chooses.
