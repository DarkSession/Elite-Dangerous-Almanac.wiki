[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / HardpointRestriction

# Type Alias: HardpointRestriction

> **HardpointRestriction** = `"mining"`

Defined in: [src/ships/slots.ts:40](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/ships/slots.ts#L40)

A restriction limiting which weapons a **hardpoint** accepts.

## Remarks

Only the Type-11 Prospector has any: four of its eight mounts take mining tools
(mining lasers and the Mining Lance, abrasion blasters, seismic charge launchers,
sub-surface displacement and extraction missiles, and the Mining Volley Repeater)
and nothing else. The journal names such a mount with a `Mining` infix —
`LargeMiningHardpoint1` — so [parseSlotName](../wiki/ships.Function.parseSlotName) recognises one on sight.
