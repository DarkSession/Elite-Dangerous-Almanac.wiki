[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / LoadoutEditException

# Class: LoadoutEditException

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:30](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L30)

An edit the current hull or build constraints cannot accept.

## Remarks

Read [`Code`](../wiki/DotNet.Ships.Class.LoadoutEditException#code-1), then [`Constraint`](../wiki/DotNet.Ships.Class.LoadoutEditException#constraint) and the properties beside it, rather than parsing the English fallback in the message.

## Constructors

### new LoadoutEditException()

> **new LoadoutEditException**(`message`, `code`, `issue?`, `slot?`)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:39](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L39)

Builds an exception describing a refused edit.

#### Parameters

##### message

`string`

The English fallback, fit for a log.

##### code

[`LoadoutEditErrorCode`](../wiki/DotNet.Ships.Enumeration.LoadoutEditErrorCode)

The stable category for the refusal.

##### issue

[`LoadoutIssue`](../wiki/DotNet.Ships.Record.LoadoutIssue)`?` = `null`

The finding the refusal reports, which names the mount and the module.

##### slot

`string?` = `null`

The mount the refusal is about, where the finding does not already name it.

### new LoadoutEditException()

> **new LoadoutEditException**()

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:52](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L52)

Builds an exception with the default message for a code.

### new LoadoutEditException()

> **new LoadoutEditException**(`message`)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:59](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L59)

Builds an exception with a message alone.

#### Parameters

##### message

`string`

The English fallback, fit for a log.

### new LoadoutEditException()

> **new LoadoutEditException**(`message`, `innerException`)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:67](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L67)

Builds an exception with a message and an inner cause.

#### Parameters

##### message

`string`

The English fallback, fit for a log.

##### innerException

`Exception`

The cause.

## Properties

### Code

> **Code**: [`LoadoutEditErrorCode`](../wiki/DotNet.Ships.Enumeration.LoadoutEditErrorCode)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:71](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L71)

The stable category for the refusal.

### Constraint

> **Constraint**: [`ModuleFitConstraint`](../wiki/DotNet.Ships.Enumeration.ModuleFitConstraint)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:80](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L80)

The fitting rule an incompatible module broke, where one is known.

### Issue

> **Issue**: [`LoadoutIssue`](../wiki/DotNet.Ships.Record.LoadoutIssue)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:74](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L74)

The finding the refusal reports, which names the mount and the module.

### Slot

> **Slot**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:77](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L77)

The mount the refusal is about.
