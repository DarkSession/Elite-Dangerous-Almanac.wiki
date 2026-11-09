[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / SlotRestriction

# Enumeration: SlotRestriction

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs:41](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs#L41)

A restriction limiting which modules a mount accepts.

## Remarks

The list is complete. No hardpoint is restricted to one mount type — fixed, gimballed or turret — and no utility mount is restricted.

Frontier gives every restricted mount a journal name of its own, so a slot key alone says which restriction applies. Two names differ from the member: a [`VesselHangar`](../wiki/DotNet.Ships.Enumeration.SlotRestriction#vesselhangar) mount is named `FighterBay01`, and [`PlanetaryApproachSuite`](../wiki/DotNet.Ships.Enumeration.SlotRestriction#planetaryapproachsuite) is the only key that carries no number.

## Enumeration Members

### Mining

> **Mining**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs:46](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs#L46)

Mining tools, on a hardpoint. Only the Type-11 Prospector has such mounts.

### Military

> **Military**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs:52](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs#L52)

Reinforcement packages and shield cell banks, on an optional internal (journal `Military01`).

### PlanetaryApproachSuite

> **PlanetaryApproachSuite**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs:58](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs#L58)

The planetary approach suite, which in turn fits nowhere else (journal `PlanetaryApproachSuite`).

### Cargo

> **Cargo**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs:61](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs#L61)

Cargo racks and fuel tanks (journal `Cargo01`).

### LimpetController

> **LimpetController**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs:64](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs#L64)

Any limpet controller (journal `LimpetController01`).

### VesselHangar

> **VesselHangar**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs:67](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs#L67)

Vessel hangars, Mk I and Mk II (journal `FighterBay01`).

### Passenger

> **Passenger**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs:70](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs#L70)

Passenger cabins, Mk I and Mk II (journal `Passenger01`).
