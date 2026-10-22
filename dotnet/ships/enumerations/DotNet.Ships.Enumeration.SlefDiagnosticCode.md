[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / SlefDiagnosticCode

# Enumeration: SlefDiagnosticCode

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:6](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L6)

Why a SLEF entry was rejected.

## Enumeration Members

### InvalidHeader

> **InvalidHeader**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:9](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L9)

The envelope header does not match the header shape.

### InvalidLoadout

> **InvalidLoadout**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:12](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L12)

The entry is not a `Loadout` event, or one of its own fields is wrong.

### InvalidModule

> **InvalidModule**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:15](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L15)

One fitted module does not match the module shape.

### InvalidEngineering

> **InvalidEngineering**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:18](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L18)

One engineering block or one of its modifiers does not match its shape.

### DuplicateSlot

> **DuplicateSlot**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:21](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L21)

Two fitted modules name the same mount.
