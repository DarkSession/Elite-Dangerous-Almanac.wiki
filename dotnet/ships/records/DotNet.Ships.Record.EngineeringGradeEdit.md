[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / EngineeringGradeEdit

# Record: EngineeringGradeEdit

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:225](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L225)

The outcome of completing a fitted module's engineering grade.

## Remarks

The quality after a change is always the best roll.

## Constructors

### new EngineeringGradeEdit()

> **new EngineeringGradeEdit**(`Kind`, `PreviousQuality?`, `Code?`, `Detail?`)

#### Parameters

##### Kind

[`EngineeringEditKind`](../wiki/DotNet.Ships.Enumeration.EngineeringEditKind)

What the edit did.

##### PreviousQuality

`double?` = `null`

The quality the fitted module reported before the edit, from zero through one. A block that stated no modifiers still reports the quality it stated, so a completed roll whose figures this call was the first to spell out reports the best roll.

##### Code

[`EngineeringEditCode`](../wiki/DotNet.Ships.Enumeration.EngineeringEditCode)`?` = `null`

The stable reason for a refusal.

##### Detail

[`EngineeringEditDetail`](../wiki/DotNet.Ships.Record.EngineeringEditDetail)`?` = `null`

What a refusal describes, which names the engineering identity.

## Properties

### Code

> **Code**: [`EngineeringEditCode`](../wiki/DotNet.Ships.Enumeration.EngineeringEditCode)`?`

The stable reason for a refusal.

### Detail

> **Detail**: [`EngineeringEditDetail`](../wiki/DotNet.Ships.Record.EngineeringEditDetail)`?`

What a refusal describes, which names the engineering identity.

### Kind

> **Kind**: [`EngineeringEditKind`](../wiki/DotNet.Ships.Enumeration.EngineeringEditKind)

What the edit did.

### PreviousQuality

> **PreviousQuality**: `double?`

The quality the fitted module reported before the edit, from zero through one. A block that stated no modifiers still reports the quality it stated, so a completed roll whose figures this call was the first to spell out reports the best roll.
