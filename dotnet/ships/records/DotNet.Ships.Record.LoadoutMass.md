[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / LoadoutMass

# Record: LoadoutMass

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:265](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L265)

What a build weighs at each load a thruster rating is read against, in tonnes.

## Remarks

State as much as the build knows. The fuel and the cargo are capacities rather than a chosen load, because those are the heaviest the build can become without being refitted. Leave one out and the loads above it go unchecked.

## Constructors

### new LoadoutMass()

> **new LoadoutMass**(`Dry`)

#### Parameters

##### Dry

`double`

The hull and every fitted module, with an empty tank and no cargo. This is the dry figure: a journal's own unladen mass excludes fuel, while the game's readout includes a full tank.

## Properties

### Cargo

> **Cargo**: `double?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:271](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L271)

The cargo capacity, as the fitted racks allow rather than as any hold now holds.

### Dry

> **Dry**: `double`

The hull and every fitted module, with an empty tank and no cargo. This is the dry figure: a journal's own unladen mass excludes fuel, while the game's readout includes a full tank.

### Fuel

> **Fuel**: `double?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:268](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L268)

The main tank's capacity. The reserve is not counted, as the flight model does not.
