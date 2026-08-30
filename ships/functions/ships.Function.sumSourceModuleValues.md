[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / sumSourceModuleValues

# Function: sumSourceModuleValues()

> **sumSourceModuleValues**(`record`): `number`

Defined in: [src/ships/source-purchase.ts:177](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/a23c4d4c7ad5888f73e07352036d2acb8948a75e/typescript/src/ships/source-purchase.ts#L177)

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
