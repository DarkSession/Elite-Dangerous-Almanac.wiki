[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / EngineeringEditDetail

# Record: EngineeringEditDetail

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:176](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L176)

What a refused engineering edit describes, in language-neutral values.

## Remarks

A caller presents a refusal in its own words. These are the values that sentence needs, and every one of them is absent where the refusal does not reach it.

## Properties

### BlueprintSymbol

> **BlueprintSymbol**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:185](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L185)

The recipe the fitted module states.

### ExperimentalEffectSymbol

> **ExperimentalEffectSymbol**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:191](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L191)

The experimental effect the edit asked for, or the one the module states.

### Grade

> **Grade**: `int?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:188](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L188)

The grade the fitted module states.

### Slot

> **Slot**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:179](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L179)

The mount key, in the build's own spelling where it holds one.

### Symbol

> **Symbol**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:182](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L182)

The fitted module's identity.

### UnresolvedLabels

> **UnresolvedLabels**: `IReadOnlyList<string>?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:194](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L194)

The modifier labels the catalogues carry no base stat for.
