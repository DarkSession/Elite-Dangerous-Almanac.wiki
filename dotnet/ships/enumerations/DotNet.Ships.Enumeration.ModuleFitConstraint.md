[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ModuleFitConstraint

# Enumeration: ModuleFitConstraint

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:74](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L74)

Why one module does not fit one mount.

## Remarks

[`BuiltInHullModule`](../wiki/DotNet.Ships.Enumeration.ModuleFitConstraint#builtinhullmodule) and [`Unfittable`](../wiki/DotNet.Ships.Enumeration.ModuleFitConstraint#unfittable) are the two constraints that do not depend on the mount. The cargo hatch comes with the hull and goes in no mount an editor can set. An unfittable module ([`OutfittingModule.Unfittable`](../wiki/DotNet.Ships.Record.OutfittingModule#unfittable-1)) is one the game fits to no mount.

## Enumeration Members

### ImmutableSlot

> **ImmutableSlot**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:77](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L77)

The mount cannot be changed at all.

### BuiltInHullModule

> **BuiltInHullModule**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:80](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L80)

The article is part of the hull rather than an outfitting module.

### Unfittable

> **Unfittable**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:83](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L83)

The game fits the module to no mount.

### ArmourRequired

> **ArmourRequired**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:86](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L86)

The armour mount takes a ship armour module and nothing else.

### WrongHullArmour

> **WrongHullArmour**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:89](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L89)

The armour belongs to another hull.

### RestrictedHull

> **RestrictedHull**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:92](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L92)

The module is sold for other hulls only.

### RestrictedMount

> **RestrictedMount**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:95](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L95)

The mount or the module reserves itself for a family the other is not in.

### WrongCoreType

> **WrongCoreType**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:98](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L98)

The core mount takes another core function.

### HardpointRequired

> **HardpointRequired**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:101](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L101)

The hardpoint takes a weapon.

### UtilityRequired

> **UtilityRequired**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:104](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L104)

The utility mount takes a utility fitting.

### OptionalInternalRequired

> **OptionalInternalRequired**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:107](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L107)

The optional internal takes an optional-internal module.

### CoreModuleInOptionalSlot

> **CoreModuleInOptionalSlot**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:110](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L110)

A core module fits its own core mount and no optional one.

### Oversized

> **Oversized**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:113](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L113)

The module is larger than the mount.

### ExactSizeRequired

> **ExactSizeRequired**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:116](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L116)

The module takes the mount of its own size and no larger one.
