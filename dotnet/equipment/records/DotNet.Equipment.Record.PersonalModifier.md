[EliteDangerousAlmanac](../wiki/DotNet.API) / [Equipment](../wiki/DotNet.Equipment) / PersonalModifier

# Record: PersonalModifier

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/PersonalEngineering.cs:23](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/362210e98b334cd7575d0734301c66c8bd2d17bd/dotnet/src/EliteDangerousAlmanac/Equipment/PersonalEngineering.cs#L23)

One stat change a personal modification makes.

## Constructors

### new PersonalModifier()

> **new PersonalModifier**(`Stat`, `Multiplier`, `RoundUp?`)

#### Parameters

##### Stat

`string`

The stat the change acts on, named as the catalogue record spells it, such as `magazineSize`.

##### Multiplier

`double`

The factor the stat is multiplied by.

##### RoundUp

`bool` = `false`

Whether the product is taken up to the next whole number. A magazine holds whole rounds, so its recipe rounds; a resistance does not.

## Properties

### Multiplier

> **Multiplier**: `double`

The factor the stat is multiplied by.

### RoundUp

> **RoundUp**: `bool`

Whether the product is taken up to the next whole number. A magazine holds whole rounds, so its recipe rounds; a resistance does not.

### Stat

> **Stat**: `string`

The stat the change acts on, named as the catalogue record spells it, such as `magazineSize`.
