[EliteDangerousAlmanac](../wiki/DotNet.API) / [Equipment](../wiki/DotNet.Equipment) / FittedPersonalWeapon

# Record: FittedPersonalWeapon

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/SuitLoadout.cs:73](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/dotnet/src/EliteDangerousAlmanac/Equipment/SuitLoadout.cs#L73)

One weapon a read loadout fitted, and what it deals.

## Constructors

### new FittedPersonalWeapon()

> **new FittedPersonalWeapon**(`Mount`, `Weapon`, `Grade`, `Modifications`, `Modifiers`, `ReloadSpeed`, `Scope`, `Metrics`, `ModuleId?`)

#### Parameters

##### Mount

`string`

The mount key the weapon sits on.

##### Weapon

[`PersonalWeapon`](../wiki/DotNet.Equipment.Record.PersonalWeapon)

The weapon itself.

##### Grade

`int`

The grade the weapon is owned at.

##### Modifications

`IReadOnlyList<`[`FittedPersonalModification`](../wiki/DotNet.Equipment.Record.FittedPersonalModification)`>`

The modifications the weapon carries.

##### Modifiers

`IReadOnlyList<`[`PersonalModifier`](../wiki/DotNet.Equipment.Record.PersonalModifier)`>`

Every stat change acting on the weapon: its own modifications, and the suit modifications that name a stat the weapon carries.

##### ReloadSpeed

`bool`

Whether the reload-speed modification is fitted.

##### Scope

`bool`

Whether the scope modification is fitted.

##### Metrics

[`PersonalWeaponMetrics`](../wiki/DotNet.Equipment.Record.PersonalWeaponMetrics)

What the weapon deals with those changes applied.

##### ModuleId

`long?` = `null`

The game's own identifier for this fitted weapon.

## Properties

### Grade

> **Grade**: `int`

The grade the weapon is owned at.

### Metrics

> **Metrics**: [`PersonalWeaponMetrics`](../wiki/DotNet.Equipment.Record.PersonalWeaponMetrics)

What the weapon deals with those changes applied.

### Modifications

> **Modifications**: `IReadOnlyList<`[`FittedPersonalModification`](../wiki/DotNet.Equipment.Record.FittedPersonalModification)`>`

The modifications the weapon carries.

### Modifiers

> **Modifiers**: `IReadOnlyList<`[`PersonalModifier`](../wiki/DotNet.Equipment.Record.PersonalModifier)`>`

Every stat change acting on the weapon: its own modifications, and the suit modifications that name a stat the weapon carries.

### ModuleId

> **ModuleId**: `long?`

The game's own identifier for this fitted weapon.

### Mount

> **Mount**: `string`

The mount key the weapon sits on.

### ReloadSpeed

> **ReloadSpeed**: `bool`

Whether the reload-speed modification is fitted.

### Scope

> **Scope**: `bool`

Whether the scope modification is fitted.

### Weapon

> **Weapon**: [`PersonalWeapon`](../wiki/DotNet.Equipment.Record.PersonalWeapon)

The weapon itself.
