[EliteDangerousAlmanac](../wiki/DotNet.API) / [Equipment](../wiki/DotNet.Equipment) / PersonalMount

# Record: PersonalMount

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/Suit.cs:21](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/0cb30388979723d5ff34b5c3d9d09b797ee6423e/dotnet/src/EliteDangerousAlmanac/Equipment/Suit.cs#L21)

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
