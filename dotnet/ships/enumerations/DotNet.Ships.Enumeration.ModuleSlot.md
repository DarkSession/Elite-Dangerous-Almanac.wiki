[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ModuleSlot

# Enumeration: ModuleSlot

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs:121](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs#L121)

The fixed mount a module is built for.

## Remarks

The eight core-internal mounts every hull has: the seven [`CoreSlotType`](../wiki/DotNet.Ships.Enumeration.CoreSlotType) functions plus [`Armour`](../wiki/DotNet.Ships.Enumeration.ModuleSlot#armour), which is a fixed mount too but is sized per hull rather than by class.

A module carries this when it fills one particular mount and nothing else. Most do not: a hardpoint weapon, a utility fitting and an optional internal each fit any mount of their kind that is big enough.

The first seven members share their numeric values with [`CoreSlotType`](../wiki/DotNet.Ships.Enumeration.CoreSlotType), so a core function converts by a plain cast.

## Enumeration Members

### PowerPlant

> **PowerPlant** = `CoreSlotType.PowerPlant`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs:124](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs#L124)

The power plant.

### Thrusters

> **Thrusters** = `CoreSlotType.Thrusters`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs:127](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs#L127)

The thrusters.

### FrameShiftDrive

> **FrameShiftDrive** = `CoreSlotType.FrameShiftDrive`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs:130](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs#L130)

The frame shift drive.

### LifeSupport

> **LifeSupport** = `CoreSlotType.LifeSupport`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs:133](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs#L133)

Life support.

### PowerDistributor

> **PowerDistributor** = `CoreSlotType.PowerDistributor`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs:136](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs#L136)

The power distributor.

### Sensors

> **Sensors** = `CoreSlotType.Sensors`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs:139](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs#L139)

The sensors.

### FuelTank

> **FuelTank** = `CoreSlotType.FuelTank`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs:142](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs#L142)

The main fuel tank.

### Armour

> **Armour** = `100`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs:147](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SlotModel.cs#L147)

The hull's armour mount, which takes the bulkheads made for that one hull.
