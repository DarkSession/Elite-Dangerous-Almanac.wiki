[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / CellBankSummary

# Record: CellBankSummary

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ShieldRecovery.cs:84](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Ships/ShieldRecovery.cs#L84)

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
