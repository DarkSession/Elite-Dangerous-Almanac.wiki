[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / SlefConstraint

# Enumeration: SlefConstraint

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:29](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L29)

The field-level rule a rejected SLEF value broke.

## Remarks

This is what a caller selects a localized message on. The [`SlefDiagnostic.Message`](../wiki/DotNet.Ships.Record.SlefDiagnostic#message-1) beside it is the English reading of the same rule.

## Enumeration Members

### ObjectRequired

> **ObjectRequired**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:32](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L32)

The value must be an object.

### StringRequired

> **StringRequired**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:35](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L35)

The value must be a string.

### BooleanRequired

> **BooleanRequired**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:38](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L38)

The value must be a boolean.

### ArrayRequired

> **ArrayRequired**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:41](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L41)

The value must be an array.

### FiniteNumberRequired

> **FiniteNumberRequired**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:44](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L44)

The value must be a finite number.

### NonNegativeNumberRequired

> **NonNegativeNumberRequired**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:47](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L47)

The value must be a finite number of zero or more.

### PriorityRange

> **PriorityRange**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:50](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L50)

The value must be a whole number from 0 to 4.

### EngineeringLevelRange

> **EngineeringLevelRange**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:53](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L53)

The value must be a whole number from 1 to 5.

### UnitInterval

> **UnitInterval**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:56](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L56)

The value must be a number from 0 to 1.

### BinaryInteger

> **BinaryInteger**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:59](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L59)

The value must be 0 or 1.

### VersionRequired

> **VersionRequired**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:62](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L62)

The value must be a string or a finite number.

### LoadoutEventRequired

> **LoadoutEventRequired**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:65](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L65)

The value must be the word `Loadout`.

### ValidLoadoutRequired

> **ValidLoadoutRequired**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:68](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L68)

The value is not a valid `Loadout` event.

### UniqueSlot

> **UniqueSlot**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:71](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L71)

No two fitted modules may name the same mount.
