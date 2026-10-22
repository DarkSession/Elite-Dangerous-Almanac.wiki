[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / sumSourceModuleValues

# Function: sumSourceModuleValues()

> **sumSourceModuleValues**(`record`): `number`

Defined in: [src/ships/source-purchase.ts:177](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/source-purchase.ts#L177)

Sum every per-slot price that the source stated.

## Parameters

### record

[`SourcePurchaseRecord`](../wiki/ships.Interface.SourcePurchaseRecord)

Purchase snapshot whose individually priced entries to add.

## Returns

`number`

The stated total in credits, or `0` when no module was individually priced.

## Remarks

This is deliberately not a replacement for [SourcePurchaseRecord.modulesValue](../wiki/ships.Interface.SourcePurchaseRecord#modulesvalue).
A capture may omit individual prices or publish an inconsistent total; comparing the
two is useful precisely because this function does not hide that discrepancy.

## Example

```ts
import {
    sumSourceModuleValues,
    type SourcePurchaseRecord,
} from '@elite-dangerous-almanac/core/ships/source-purchase';

declare const paid: SourcePurchaseRecord;
const partsAgree = paid.modulesValue === sumSourceModuleValues(paid);
```
