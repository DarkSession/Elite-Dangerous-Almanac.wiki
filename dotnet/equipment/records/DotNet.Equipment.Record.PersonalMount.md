[EliteDangerousAlmanac](../wiki/DotNet.API) / [Equipment](../wiki/DotNet.Equipment) / PersonalMount

# Record: PersonalMount

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/Suit.cs:21](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/dotnet/src/EliteDangerousAlmanac/Equipment/Suit.cs#L21)

One weapon mount on a suit.

## Constructors

### new PersonalMount()

> **new PersonalMount**(`Key`, `Kind`)

#### Parameters

##### Key

`string`

Frontier's journal slot name, such as `PrimaryWeapon1`. A loadout event's module joins straight onto a mount by this key, without a positional index.

##### Kind

[`PersonalWeaponSlot`](../wiki/DotNet.Equipment.Enumeration.PersonalWeaponSlot)

Which weapons the mount takes. A weapon whose slot equals it fits.

## Properties

### Key

> **Key**: `string`

Frontier's journal slot name, such as `PrimaryWeapon1`. A loadout event's module joins straight onto a mount by this key, without a positional index.

### Kind

> **Kind**: [`PersonalWeaponSlot`](../wiki/DotNet.Equipment.Enumeration.PersonalWeaponSlot)

Which weapons the mount takes. A weapon whose slot equals it fits.
