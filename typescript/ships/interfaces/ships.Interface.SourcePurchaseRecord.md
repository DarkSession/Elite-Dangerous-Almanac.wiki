[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / SourcePurchaseRecord

# Interface: SourcePurchaseRecord

Defined in: [src/ships/source-purchase.ts:54](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/source-purchase.ts#L54)

An immutable snapshot of the credit figures carried by one captured loadout.

Every top-level figure can be `null`: absence means the source stated no value, not
that the hull or modules were free. Likewise, [moduleValues](#modulevalues) contains only
individually priced slots. The snapshot remains unchanged when its owning
[ShipLoadout](../wiki/ships.Class.ShipLoadout) is edited because it describes the source capture, not the live
fit.

## Example

```ts
import { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';
import {
    getSourceModuleValue,
    sumSourceModuleValues,
} from '@elite-dangerous-almanac/core/ships/source-purchase';

declare const slefJson: string;

const build = ShipLoadout.fromSlef(slefJson);
const paid = build.sourcePurchase;
if (paid) {
    paid.hullValue; // captured hull price, or null
    getSourceModuleValue(paid, 'PowerPlant')?.value; // captured slot price
    sumSourceModuleValues(paid); // sum of individually priced modules
}
```

## Properties

### hullValue

> `readonly` **hullValue**: `number` \| `null`

Defined in: [src/ships/source-purchase.ts:56](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/source-purchase.ts#L56)

Hull cost in credits as the source stated it, or `null` if it stated none.

***

### moduleCount

> `readonly` **moduleCount**: `number`

Defined in: [src/ships/source-purchase.ts:64](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/source-purchase.ts#L64)

Total modules listed by the capture, including entries with no price.

***

### modulesValue

> `readonly` **modulesValue**: `number` \| `null`

Defined in: [src/ships/source-purchase.ts:58](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/source-purchase.ts#L58)

Fitted-module cost in credits as the source stated it, or `null` if absent.

***

### moduleValues

> `readonly` **moduleValues**: readonly [`SourceModuleValue`](../wiki/ships.Interface.SourceModuleValue)[]

Defined in: [src/ships/source-purchase.ts:62](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/source-purchase.ts#L62)

Individually priced slots, in capture order; unpriced slots are absent.

***

### rebuy

> `readonly` **rebuy**: `number` \| `null`

Defined in: [src/ships/source-purchase.ts:60](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/source-purchase.ts#L60)

Insurance rebuy in credits as the source stated it, or `null` if absent.
