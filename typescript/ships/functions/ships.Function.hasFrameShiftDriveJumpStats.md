[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / hasFrameShiftDriveJumpStats

# Function: hasFrameShiftDriveJumpStats()

> **hasFrameShiftDriveJumpStats**\<`T`\>(`module`): `module is T & FrameShiftDriveJumpStats`

Defined in: [src/ships/module-capabilities.ts:130](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/module-capabilities.ts#L130)

Test for complete frame-shift-drive jump constants.

## Type Parameters

### T

`T` *extends* [`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats)

## Parameters

### module

`T` \| `null` \| `undefined`

A catalogue result or custom sparse record, including `null`.

## Returns

`module is T & FrameShiftDriveJumpStats`

Whether all fields in [FrameShiftDriveJumpStats](../wiki/ships.Interface.FrameShiftDriveJumpStats) are numeric.

## Example

```ts
import type { OutfittingModuleStats } from '@elite-dangerous-almanac/core/ships/modules';
import { singleJumpRange } from '@elite-dangerous-almanac/core/ships/jump-range';
import { hasFrameShiftDriveJumpStats } from '@elite-dangerous-almanac/core/ships/module-capabilities';

declare const record: OutfittingModuleStats | null;

if (hasFrameShiftDriveJumpStats(record)) singleJumpRange(500, record.maxFuel, record);
```
