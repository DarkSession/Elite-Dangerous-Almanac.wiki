[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ModifierMethod

# Enumeration: ModifierMethod

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Engineering.cs:10](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Ships/Engineering.cs#L10)

How a modifier value is applied to a base stat.

## Enumeration Members

### Multiplicative

> **Multiplicative**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Engineering.cs:13](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Ships/Engineering.cs#L13)

The values compound: the result is the base times the product of one plus each value.

### Additive

> **Additive**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Engineering.cs:16](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Ships/Engineering.cs#L16)

The values add: the result is the base plus the sum of the values.

### Overwrite

> **Overwrite**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Engineering.cs:19](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Ships/Engineering.cs#L19)

The value replaces the base outright.
