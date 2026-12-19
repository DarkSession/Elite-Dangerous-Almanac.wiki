[EliteDangerousAlmanac](../wiki/DotNet.API) / [Equipment](../wiki/DotNet.Equipment) / SuitGrade

# Record: SuitGrade

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/Suit.cs:39](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Equipment/Suit.cs#L39)

The stats of one suit at one grade.

## Remarks

A suit defends in two layers, and each layer has its own four resistances. The four here are the armour's, which the Damage Resistance modification moves. The shield's four sit on [`Suit`](../wiki/DotNet.Equipment.Record.Suit), because a grade leaves them alone.

## Constructors

### new SuitGrade()

> **new SuitGrade**(`Symbol`, `ModificationSlots`, `ShieldStrength`, `ShieldRegeneration`, `ArmourKineticResistance`, `ArmourThermalResistance`, `ArmourPlasmaResistance`, `ArmourExplosiveResistance`)

#### Parameters

##### Symbol

`string`

Frontier's item symbol for this exact suit and grade.

##### ModificationSlots

`int`

Permanent modification slots, from zero through four.

##### ShieldStrength

`double`

Shield strength in shield points.

##### ShieldRegeneration

`double`

Shield points restored each second.

##### ArmourKineticResistance

`double`

The armour's kinetic resistance as a fraction. A negative figure takes more damage.

##### ArmourThermalResistance

`double`

The armour's thermal resistance as a fraction.

##### ArmourPlasmaResistance

`double`

The armour's plasma resistance as a fraction.

##### ArmourExplosiveResistance

`double`

The armour's explosive resistance as a fraction.

## Properties

### ArmourExplosiveResistance

> **ArmourExplosiveResistance**: `double`

The armour's explosive resistance as a fraction.

### ArmourKineticResistance

> **ArmourKineticResistance**: `double`

The armour's kinetic resistance as a fraction. A negative figure takes more damage.

### ArmourPlasmaResistance

> **ArmourPlasmaResistance**: `double`

The armour's plasma resistance as a fraction.

### ArmourThermalResistance

> **ArmourThermalResistance**: `double`

The armour's thermal resistance as a fraction.

### ModificationSlots

> **ModificationSlots**: `int`

Permanent modification slots, from zero through four.

### ShieldRegeneration

> **ShieldRegeneration**: `double`

Shield points restored each second.

### ShieldStrength

> **ShieldStrength**: `double`

Shield strength in shield points.

### Symbol

> **Symbol**: `string`

Frontier's item symbol for this exact suit and grade.
