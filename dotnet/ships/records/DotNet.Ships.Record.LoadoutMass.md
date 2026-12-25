[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / LoadoutMass

# Record: LoadoutMass

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:267](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L267)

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

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:273](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L273)

The cargo capacity, as the fitted racks allow rather than as any hold now holds.

### Dry

> **Dry**: `double`

The hull and every fitted module, with an empty tank and no cargo. This is the dry figure: a journal's own unladen mass excludes fuel, while the game's readout includes a full tank.

### Fuel

> **Fuel**: `double?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:270](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L270)

The main tank's capacity. The reserve is not counted, as the flight model does not.
