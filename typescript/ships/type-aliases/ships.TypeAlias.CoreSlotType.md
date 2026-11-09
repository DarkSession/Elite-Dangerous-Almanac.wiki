[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / CoreSlotType

# Type Alias: CoreSlotType

> **CoreSlotType** = `"powerPlant"` \| `"thrusters"` \| `"frameShiftDrive"` \| `"lifeSupport"` \| `"powerDistributor"` \| `"sensors"` \| `"fuelTank"`

Defined in: [src/ships/slots.ts:132](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/slots.ts#L132)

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
