[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / CellBankSummary

# Interface: CellBankSummary

Defined in: [src/ships/shield-recovery.ts:99](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/shield-recovery.ts#L99)

Every fitted shield cell bank and the combined pool available from powered banks.

## Remarks

Frozen — nested records and lists included — so a result can be held, cached and
shared without a defensive copy. Derive a changed figure with a spread rather than
by assigning into one.

## Properties

### banks

> `readonly` **banks**: readonly [`CellBankMetrics`](../wiki/ships.Interface.CellBankMetrics)[]

Defined in: [src/ships/shield-recovery.ts:101](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/shield-recovery.ts#L101)

Fitted banks in slot order.

***

### totalCells

> `readonly` **totalCells**: `number`

Defined in: [src/ships/shield-recovery.ts:105](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/shield-recovery.ts#L105)

Cells aboard across every powered bank.

***

### totalRestorable

> `readonly` **totalRestorable**: `number`

Defined in: [src/ships/shield-recovery.ts:103](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/shield-recovery.ts#L103)

Megajoules restorable across every powered bank and cell.
