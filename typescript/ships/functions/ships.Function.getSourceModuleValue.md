[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / getSourceModuleValue

# Function: getSourceModuleValue()

> **getSourceModuleValue**(`record`, `slotKey`): [`SourceModuleValue`](../wiki/ships.Interface.SourceModuleValue) \| `null`

Defined in: [src/ships/source-purchase.ts:140](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/ships/source-purchase.ts#L140)

Find the captured purchase entry for one slot.

## Parameters

### record

[`SourcePurchaseRecord`](../wiki/ships.Interface.SourcePurchaseRecord)

Purchase snapshot to query.

### slotKey

`string`

Slot key such as `"PowerPlant"`. An exact spelling wins; otherwise
matching folds case and ignores surrounding whitespace, as every identifier lookup in
the library does, so journal and lower-cased SLEF keys interoperate.

## Returns

[`SourceModuleValue`](../wiki/ships.Interface.SourceModuleValue) \| `null`

The frozen entry, or `null` when the source priced no module in that slot.
`null` never means the module was free.

## Throws

If `slotKey` is present and not a string. A nullish `slotKey` is a
miss, answered the way a slot the source did not price is.

## Example

```ts
import {
    getSourceModuleValue,
    type SourcePurchaseRecord,
} from '@elite-dangerous-almanac/core/ships/source-purchase';

declare const paid: SourcePurchaseRecord;
getSourceModuleValue(paid, 'FrameShiftDrive')?.value; // captured credits
```
