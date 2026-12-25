[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / OutfittingFamilyId

# Enumeration: OutfittingFamilyId

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:21](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L21)

A stable identifier for an outfitting module family.

## Remarks

A family is coarser than an engineering group and finer than an outfitting category: ordinary, Bi-Weave and Prismatic generators all sit in [`ShieldGenerators`](../wiki/DotNet.Ships.Enumeration.OutfittingFamilyId#shieldgenerators), while the eight core mounts each have their own family.

Every module carries one, core modules included, so an outfitting screen can group every choice a loadout offers without a taxonomy of its own. Closely related variants share a family: a Mk II or corrosion-resistant rack is a cargo rack, and a Powerplay or pre-engineered variant stays with its base weapon.

The canonical English display name of each family comes from [`OutfittingFamilies.DisplayName`](../wiki/DotNet.Ships.Class.OutfittingFamilies#displayname); a localized one comes from the i18n area.

## Enumeration Members

### Armour

> **Armour**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:24](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L24)

Armour.

### PowerPlants

> **PowerPlants**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:27](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L27)

Power Plants.

### Engines

> **Engines**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:30](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L30)

Engines.

### Fsd

> **Fsd**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:33](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L33)

FSD.

### LifeSupport

> **LifeSupport**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:36](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L36)

Life Support.

### PowerDistributors

> **PowerDistributors**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:39](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L39)

Power Distributors.

### Sensors

> **Sensors**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:42](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L42)

Sensors.

### FuelTanks

> **FuelTanks**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:45](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L45)

Fuel Tanks.

### DockingComputers

> **DockingComputers**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:48](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L48)

Docking Computers.

### ShieldGenerators

> **ShieldGenerators**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:51](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L51)

Shield Generators.

### ShieldCellBanks

> **ShieldCellBanks**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:54](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L54)

Shield Cell Banks.

### CargoRacks

> **CargoRacks**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:57](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L57)

Cargo Racks.

### HatchBreakerLimpets

> **HatchBreakerLimpets**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:60](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L60)

Hatch Breaker Limpets.

### SurfaceScanners

> **SurfaceScanners**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:63](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L63)

Surface Scanners.

### FuelScoops

> **FuelScoops**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:66](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L66)

Fuel Scoops.

### Refineries

> **Refineries**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:69](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L69)

Refineries.

### FsdInterdictors

> **FsdInterdictors**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:72](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L72)

FSD Interdictors.

### Afms

> **Afms**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:75](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L75)

AFMs.

### HullReinforcements

> **HullReinforcements**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:78](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L78)

Hull Reinforcements.

### CollectorLimpets

> **CollectorLimpets**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:81](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L81)

Collector Limpets.

### FuelTransferLimpets

> **FuelTransferLimpets**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:84](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L84)

Fuel Transfer Limpets.

### ProspectingLimpets

> **ProspectingLimpets**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:87](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L87)

Prospecting Limpets.

### PlanetaryVehicleHangars

> **PlanetaryVehicleHangars**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:90](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L90)

Planetary Vehicle Hangars.

### PlanetaryApproachSuites

> **PlanetaryApproachSuites**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:93](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L93)

Planetary Approach Suites.

### CargoHatches

> **CargoHatches**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:96](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L96)

Cargo Hatches.

### PassengerCabins

> **PassengerCabins**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:99](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L99)

Passenger Cabins.

### VesselHangars

> **VesselHangars**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:102](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L102)

Vessel Hangars.

### ModuleReinforcements

> **ModuleReinforcements**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:105](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L105)

Module Reinforcements.

### RepairLimpets

> **RepairLimpets**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:108](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L108)

Repair Limpets.

### ResearchLimpets

> **ResearchLimpets**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:111](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L111)

Research Limpets.

### DecontaminationLimpets

> **DecontaminationLimpets**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:114](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L114)

Decontamination Limpets.

### GuardianShieldReinforcementPackages

> **GuardianShieldReinforcementPackages**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:117](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L117)

Guardian Shield Reinforcement Packages.

### FsdBoosters

> **FsdBoosters**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:120](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L120)

FSD Boosters.

### GuardianHybridPowerDistributors

> **GuardianHybridPowerDistributors**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:123](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L123)

Guardian Hybrid Power Distributors.

### GuardianHybridPowerPlants

> **GuardianHybridPowerPlants**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:126](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L126)

Guardian Hybrid Power Plants.

### ReconLimpets

> **ReconLimpets**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:129](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L129)

Recon Limpets.

### FlightAssists

> **FlightAssists**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:132](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L132)

Flight Assists.

### MiningMultiLimpetControllers

> **MiningMultiLimpetControllers**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:135](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L135)

Mining Multi-Limpet Controllers.

### MultiLimpetControllers

> **MultiLimpetControllers**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:138](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L138)

Multi-Limpet Controllers.

### ExperimentalWeaponStabilisers

> **ExperimentalWeaponStabilisers**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:141](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L141)

Experimental Weapon Stabilisers.

### EmissionsSinkStabilisers

> **EmissionsSinkStabilisers**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:144](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L144)

Emissions Sink Stabilisers.

### PulseLasers

> **PulseLasers**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:147](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L147)

Pulse Lasers.

### BurstLasers

> **BurstLasers**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:150](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L150)

Burst Lasers.

### BeamLasers

> **BeamLasers**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:153](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L153)

Beam Lasers.

### Cannons

> **Cannons**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:156](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L156)

Cannons.

### FragmentCannons

> **FragmentCannons**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:159](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L159)

Fragment Cannons.

### MultiCannons

> **MultiCannons**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:162](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L162)

Multi-cannons.

### PlasmaAccelerators

> **PlasmaAccelerators**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:165](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L165)

Plasma Accelerators.

### RailGuns

> **RailGuns**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:168](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L168)

Rail Guns.

### Missiles

> **Missiles**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:171](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L171)

Missiles.

### Mines

> **Mines**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:174](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L174)

Mines.

### Torpedoes

> **Torpedoes**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:177](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L177)

Torpedoes.

### MiningLasers

> **MiningLasers**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:180](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L180)

Mining Lasers.

### RemoteReleaseFlakLaunchers

> **RemoteReleaseFlakLaunchers**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:183](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L183)

Remote Release Flak Launchers.

### AxMissileRacks

> **AxMissileRacks**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:186](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L186)

AX Missile Racks.

### AxMultiCannons

> **AxMultiCannons**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:189](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L189)

AX Multi-Cannons.

### GuardianGaussCannons

> **GuardianGaussCannons**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:192](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L192)

Guardian Gauss Cannons.

### RemoteReleaseFlechetteLaunchers

> **RemoteReleaseFlechetteLaunchers**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:195](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L195)

Remote Release Flechette Launchers.

### GuardianPlasmaChargers

> **GuardianPlasmaChargers**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:198](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L198)

Guardian Plasma Chargers.

### GuardianShardCannons

> **GuardianShardCannons**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:201](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L201)

Guardian Shard Cannons.

### ShockCannons

> **ShockCannons**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:204](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L204)

Shock Cannons.

### SubSurfaceDisplacementMissiles

> **SubSurfaceDisplacementMissiles**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:207](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L207)

Sub-Surface Displacement Missiles.

### AbrasionBlasters

> **AbrasionBlasters**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:210](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L210)

Abrasion Blasters.

### MiningTools

> **MiningTools**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:213](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L213)

Mining Tools.

### SubSurfaceExtractionMissiles

> **SubSurfaceExtractionMissiles**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:216](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L216)

Sub-Surface Extraction Missiles.

### GuardianNaniteTorpedoPylons

> **GuardianNaniteTorpedoPylons**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:219](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L219)

Guardian Nanite Torpedo Pylons.

### ChaffLaunchers

> **ChaffLaunchers**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:222](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L222)

Chaff Launchers.

### Ecms

> **Ecms**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:225](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L225)

ECMs.

### HeatsinkLaunchers

> **HeatsinkLaunchers**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:228](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L228)

Heatsink Launchers.

### PointDefence

> **PointDefence**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:231](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L231)

Point Defence.

### ManifestScanners

> **ManifestScanners**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:234](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L234)

Manifest Scanners.

### WakeScanners

> **WakeScanners**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:237](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L237)

Wake Scanners.

### KillWarrantScanners

> **KillWarrantScanners**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:240](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L240)

Kill Warrant Scanners.

### ManifestScanNeutralisers

> **ManifestScanNeutralisers**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:243](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L243)

Manifest Scan Neutralisers.

### ScannerScramblers

> **ScannerScramblers**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:246](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L246)

Scanner Scramblers.

### ShieldBoosters

> **ShieldBoosters**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:249](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L249)

Shield Boosters.

### ShutdownFieldNeutralisers

> **ShutdownFieldNeutralisers**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:252](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L252)

Shutdown Field Neutralisers.

### XenoScanners

> **XenoScanners**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:255](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L255)

Xeno Scanners.

### PulseWaveAnalyser

> **PulseWaveAnalyser**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:258](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L258)

Pulse Wave Analyser.

### CausticSinkLaunchers

> **CausticSinkLaunchers**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs:261](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilyId.cs#L261)

Caustic Sink Launchers.
