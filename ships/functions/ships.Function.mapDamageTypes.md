[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / mapDamageTypes

# Function: mapDamageTypes()

> **mapDamageTypes**(`value`): [`DamageTypeValues`](../wiki/ships.Interface.DamageTypeValues)

Defined in: [src/ships/resistances.ts:132](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/b98ba3077b21ac41630df14f789b1cacda56d20f/typescript/src/ships/resistances.ts#L132)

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
