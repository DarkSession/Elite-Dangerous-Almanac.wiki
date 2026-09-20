[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / CellBankSummary

# Record: CellBankSummary

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ShieldRecovery.cs:84](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/32a8a5ef8b5c10b65f8e9e188df5ab695c614d8b/dotnet/src/EliteDangerousAlmanac/Ships/ShieldRecovery.cs#L84)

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
