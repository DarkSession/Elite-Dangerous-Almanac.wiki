[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / CoreSlotType

# Type Alias: CoreSlotType

> **CoreSlotType** = `"powerPlant"` \| `"thrusters"` \| `"frameShiftDrive"` \| `"lifeSupport"` \| `"powerDistributor"` \| `"sensors"` \| `"fuelTank"`

Defined in: [src/ships/slots.ts:131](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/ships/slots.ts#L131)

The seven fixed core-internal mounts, by function.

## Remarks

These are **not** slot keys. A core mount has two names: this camelCase *function*
(`BuildSlot.core`) and the journal's PascalCase *slot key* (`BuildSlot.key`), which
is what every `slotKey` argument wants. Two of the pairs are not even the same word:

| `core` (function) | `key` (journal slot) |
| --- | --- |
| `powerPlant` | `PowerPlant` |
| `thrusters` | `MainEngines` |
| `frameShiftDrive` | `FrameShiftDrive` |
| `lifeSupport` | `LifeSupport` |
| `powerDistributor` | `PowerDistributor` |
| `sensors` | `Radar` |
| `fuelTank` | `FuelTank` |
