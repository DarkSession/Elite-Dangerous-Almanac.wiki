[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / CalculationResult

# Class: CalculationResult

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs:118](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/38fef6602abe7d56745b1f9ad33ab5d880dc5241/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs#L118)

Builds a [`CalculationResult<T>`](../wiki/DotNet.Ships.Class.CalculationResult-1).

## Methods

### Of()

> `static` **Of**\<`T`\>(`value`): [`CalculationResult`](../wiki/DotNet.Ships.Class.CalculationResult-1)`<T>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs:128](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/38fef6602abe7d56745b1f9ad33ab5d880dc5241/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs#L128)

Wraps a value that is already known.

#### Parameters

##### value

`T`

The known value.

#### Returns

[`CalculationResult`](../wiki/DotNet.Ships.Class.CalculationResult-1)`<T>`

A complete result that names no issue.

#### Exceptions

`ArgumentNullException`

`value` is `null`.

### Unavailable()

> `static` **Unavailable**\<`T`\>(`issues`): [`CalculationResult`](../wiki/DotNet.Ships.Class.CalculationResult-1)`<T>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs:138](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/38fef6602abe7d56745b1f9ad33ab5d880dc5241/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs#L138)

Wraps the inputs that stopped the calculation.

#### Parameters

##### issues

`IReadOnlyList<`[`CalculationIssue`](../wiki/DotNet.Ships.Record.CalculationIssue)`>`

The missing or unavailable inputs. There must be at least one.

#### Returns

[`CalculationResult`](../wiki/DotNet.Ships.Class.CalculationResult-1)`<T>`

An incomplete result.

#### Exceptions

`ArgumentNullException`

`issues` is `null`.

`ArgumentException`

`issues` is empty.

### Unavailable()

> `static` **Unavailable**\<`T`\>(`issue`): [`CalculationResult`](../wiki/DotNet.Ships.Class.CalculationResult-1)`<T>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs:156](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/38fef6602abe7d56745b1f9ad33ab5d880dc5241/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs#L156)

Wraps the one input that stopped the calculation.

#### Parameters

##### issue

[`CalculationIssue`](../wiki/DotNet.Ships.Record.CalculationIssue)

The missing or unavailable input.

#### Returns

[`CalculationResult`](../wiki/DotNet.Ships.Class.CalculationResult-1)`<T>`

An incomplete result.

#### Exceptions

`ArgumentNullException`

`issue` is `null`.
