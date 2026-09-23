[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / MassStabilityAssessment

# Interface: MassStabilityAssessment

Defined in: [src/astro/star-physics.ts:85](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/astro/star-physics.ts#L85)

A star whose mass exceeds a limit its kind should not be able to exceed.

## Properties

### limit

> `readonly` **limit**: [`MassStabilityLimit`](../wiki/astro.TypeAlias.MassStabilityLimit)

Defined in: [src/astro/star-physics.ts:87](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/astro/star-physics.ts#L87)

The limit that was passed.

***

### limitSolarMasses

> `readonly` **limitSolarMasses**: `number`

Defined in: [src/astro/star-physics.ts:89](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/astro/star-physics.ts#L89)

That limit's value, in solar masses.

***

### severity

> `readonly` **severity**: `"warning"` \| `"danger"`

Defined in: [src/astro/star-physics.ts:96](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/astro/star-physics.ts#L96)

How far outside expectation the star is: `warning` for a neutron star past the
theoretical TOV limit but still in the mass range the game generates freely, `danger`
for a white dwarf past the Chandrasekhar limit, which should not be a white dwarf at
all, or a neutron star past the mass where the game's own population drops off.
