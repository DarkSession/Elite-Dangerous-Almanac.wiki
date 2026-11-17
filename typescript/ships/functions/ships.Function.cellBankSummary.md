[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / cellBankSummary

# Function: cellBankSummary()

> **cellBankSummary**(`banks`): [`CellBankSummary`](../wiki/ships.Interface.CellBankSummary)

Defined in: [src/ships/shield-recovery.ts:197](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/shield-recovery.ts#L197)

Aggregate fitted shield cell banks while retaining their individual power state.

## Parameters

### banks

readonly [`CellBankInput`](../wiki/ships.Interface.CellBankInput)[]

Banks in the order their slots should be reported.

## Returns

[`CellBankSummary`](../wiki/ships.Interface.CellBankSummary)

Frozen per-bank metrics and totals over powered banks. An empty input returns
an empty bank list and zero totals.

## Throws

If any bank's `powered` value is not a boolean.

## Example

```ts
import { cellBankSummary } from '@elite-dangerous-almanac/core/ships/shield-recovery';

cellBankSummary([{
  slot: 'Slot01_Size6', symbol: 'bank', reinforcementRate: 12,
  cells: 4, spinUp: 5, duration: 1, heat: 170, powered: true,
}]).totalRestorable; // -> 48
```
