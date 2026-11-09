[EliteDangerousAlmanac](../wiki/DotNet.API) / [Equipment](../wiki/DotNet.Equipment) / PersonalToolCatalogue

# Class: PersonalToolCatalogue

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/PersonalToolCatalogue.cs:14](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/dotnet/src/EliteDangerousAlmanac/Equipment/PersonalToolCatalogue.cs#L14)

The suit-tool catalogue and the lookup that searches it.

## Remarks

The catalogue loads from its shared data file on first use. Every record is immutable, so one caller cannot change another caller's answers.

## Properties

### All

> `static` **All**: `IReadOnlyList<`[`PersonalTool`](../wiki/DotNet.Equipment.Record.PersonalTool)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/PersonalToolCatalogue.cs:22](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/dotnet/src/EliteDangerousAlmanac/Equipment/PersonalToolCatalogue.cs#L22)

Every suit tool.

## Methods

### FindById()

> `static` **FindById**(`id`): [`PersonalTool`](../wiki/DotNet.Equipment.Record.PersonalTool)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/PersonalToolCatalogue.cs:28](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/dotnet/src/EliteDangerousAlmanac/Equipment/PersonalToolCatalogue.cs#L28)

Finds a tool by its library identifier.

#### Parameters

##### id

`string?`

The identifier, such as `energylink`.

#### Returns

[`PersonalTool`](../wiki/DotNet.Equipment.Record.PersonalTool)`?`

The tool, or `null` for an identifier no tool carries.

#### Remarks

Case and surrounding whitespace are ignored. An absent identifier is a miss.
