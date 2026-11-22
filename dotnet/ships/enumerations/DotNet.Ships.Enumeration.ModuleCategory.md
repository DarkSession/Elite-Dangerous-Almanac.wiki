[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ModuleCategory

# Enumeration: ModuleCategory

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleIdentity.cs:6](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/dotnet/src/EliteDangerousAlmanac/Ships/ModuleIdentity.cs#L6)

Frontier's outfitting category — which kind of slot a module fits.

## Enumeration Members

### Core

> **Core**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleIdentity.cs:14](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/dotnet/src/EliteDangerousAlmanac/Ships/ModuleIdentity.cs#L14)

The core internals every hull must fit: armour, power plant, thrusters, frame shift drive, life support, power distributor, sensors and fuel tank. Frontier's own registry calls this category "standard". A fuel tank is a core module that also fits an optional slot.

### Internal

> **Internal**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleIdentity.cs:22](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/dotnet/src/EliteDangerousAlmanac/Ships/ModuleIdentity.cs#L22)

Optional internals — cargo racks, shield generators, fuel scoops, passenger cabins, limpet controllers and the rest. The registry also files two kinds of article here that no optional slot takes: the built-in cargo hatch, and the Guardian hybrid power plants and distributors, which go in a core mount.

### Hardpoint

> **Hardpoint**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleIdentity.cs:25](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/dotnet/src/EliteDangerousAlmanac/Ships/ModuleIdentity.cs#L25)

The weapons and tools mounted on a hardpoint.

### Utility

> **Utility**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleIdentity.cs:31](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/dotnet/src/EliteDangerousAlmanac/Ships/ModuleIdentity.cs#L31)

The small utility-mount fittings: chaff, heat sinks, point defence, shield boosters and scanners.
