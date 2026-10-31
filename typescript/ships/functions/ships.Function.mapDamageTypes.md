[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / mapDamageTypes

# Function: mapDamageTypes()

> **mapDamageTypes**(`value`): [`DamageTypeValues`](../wiki/ships.Interface.DamageTypeValues)

Defined in: [src/ships/resistances.ts:133](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/resistances.ts#L133)

Build a [DamageTypeValues](../wiki/ships.Interface.DamageTypeValues) by calling `value` once per damage type.

## Parameters

### value

(`type`) => `number`

Called with each damage type in turn; returns that type's figure.

## Returns

[`DamageTypeValues`](../wiki/ships.Interface.DamageTypeValues)

The four figures in one record.

## Remarks

Every [DamageTypeValues](../wiki/ships.Interface.DamageTypeValues) this module, `./shields` and `./armour` return is
assembled here, so the four names are written out once rather than at each site that
fans out over them.

## Example

```ts
import { mapDamageTypes } from '@elite-dangerous-almanac/core/ships/resistances';
import type {
    DamageResistances,
    DamageTypeValues,
} from '@elite-dangerous-almanac/core/ships/resistances';

declare const incoming: DamageTypeValues; // the resistible share of incoming damage
declare const shields: DamageResistances;

// What each type actually lands, the resistances having taken their share.
mapDamageTypes((type) => incoming[type] * (1 - shields[type]));
```
