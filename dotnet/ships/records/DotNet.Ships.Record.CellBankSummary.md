[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / CellBankSummary

# Record: CellBankSummary

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ShieldRecovery.cs:84](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/dotnet/src/EliteDangerousAlmanac/Ships/ShieldRecovery.cs#L84)

Every fitted shield cell bank, and the pool the powered ones make between them.

## Constructors

### new CellBankSummary()

> **new CellBankSummary**(`Banks`, `TotalRestorable`, `TotalCells`)

#### Parameters

##### Banks

`IReadOnlyList<`[`CellBankMetrics`](../wiki/DotNet.Ships.Record.CellBankMetrics)`>`

The fitted banks in slot order.

##### TotalRestorable

`double`

The megajoules restorable across every powered bank and cell.

##### TotalCells

`double`

The cells aboard across every powered bank.

## Properties

### Banks

> **Banks**: `IReadOnlyList<`[`CellBankMetrics`](../wiki/DotNet.Ships.Record.CellBankMetrics)`>`

The fitted banks in slot order.

### TotalCells

> **TotalCells**: `double`

The cells aboard across every powered bank.

### TotalRestorable

> **TotalRestorable**: `double`

The megajoules restorable across every powered bank and cell.
