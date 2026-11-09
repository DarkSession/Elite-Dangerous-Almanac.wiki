[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / BodyScanEvent

# Interface: BodyScanEvent

Defined in: [src/astro/body-scan.ts:364](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L364)

A journal `Scan` event — one scanned star, planet, moon or belt cluster, and the
library's import shape for body data.

## Remarks

Elite Dangerous writes one `Scan` line per body whenever the discovery scanner, the FSS
or a nav beacon resolves it, and that line is the community's lingua franca for bodies:
EDDN relays it, EDSM and Spansh store it, every journal-reading app already holds it.
So it is what this library takes in, field for field — the journal's own names,
capitalisation and units — and a parsed line is already this type:

```ts
const scan = JSON.parse(line) as BodyScanEvent;
```

**Units are the journal's, and they are not the ones the game's UI shows.** Radii and
orbital distances are metres, not light-seconds; pressure is pascals, not atmospheres;
surface gravity is m/s², not g; `AxialTilt` is radians while every other angle is
degrees. Every field below says which, because getting this wrong is silent — a
plausible number in the wrong scale.

**Almost every field is optional, because almost every field is conditional.** A star's
line carries no [PlanetClass](../wiki/astro.Interface.BodyProperties#planetclass), a planet's no
[StarType](../wiki/astro.Interface.BodyProperties#startype), a belt cluster's little beyond its identity, and a body
with no rings no [ReserveLevel](../wiki/astro.Interface.BodyProperties#reservelevel). Only `ScanType`, `BodyName`,
`BodyID`, `StarSystem`, `SystemAddress`, `DistanceFromArrivalLS`, `WasDiscovered` and
`WasMapped` are written for every body. Treat a missing field as "not written for this
body, or not resolved by this scan" — never as a zero.

**A body has no id64 of its own.** [SystemAddress](#systemaddress) identifies the
system and [BodyID](#bodyid) the body within it; the pair is the identity to
store and join on.

`event` and `timestamp` name the journal line rather than the body, and are optional so
that a record reassembled from a database or an EDDN message is still this type.

## Examples

A parsed line is already the interface, and its address goes straight into the rest of
the astro API.

```ts
import type { BodyScanEvent } from '@elite-dangerous-almanac/core/astro';
import { ProceduralSystem } from '@elite-dangerous-almanac/core/astro/procedural-system';

const scan: BodyScanEvent = {
    event: 'Scan',
    ScanType: 'Detailed',
    BodyName: 'Synuefe EN-H d11-96 A 1',
    BodyID: 3,
    StarSystem: 'Synuefe EN-H d11-96',
    SystemAddress: 3309179996515,
    DistanceFromArrivalLS: 543.2,
    WasDiscovered: false,
    WasMapped: false,
};

ProceduralSystem.fromSystemAddress(scan.SystemAddress).massCode; // -> 'd'
```

Which kind of body a line describes is told by which fields it carries: `StarType` for
a star, `PlanetClass` for a planet or moon, neither for a belt cluster.

```ts
import type { BodyScanEvent } from '@elite-dangerous-almanac/core/astro';

declare const scan: BodyScanEvent;

const kind =
    scan.StarType !== undefined
        ? 'star'
        : scan.PlanetClass !== undefined
          ? 'planet'
          : 'belt cluster or barycentre';
```

A landable body's [Materials](../wiki/astro.Interface.BodyProperties#materials) name journal material symbols, which
the materials catalogue reads directly.

```ts
import { getMaterialBySymbol } from '@elite-dangerous-almanac/core/materials';

getMaterialBySymbol('sulphur')?.name; // -> 'Sulphur'
```

## Extends

- [`BodyProperties`](../wiki/astro.Interface.BodyProperties)

## Properties

### AbsoluteMagnitude?

> `readonly` `optional` **AbsoluteMagnitude?**: `number`

Defined in: [src/astro/body-scan.ts:192](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L192)

The star's absolute magnitude — smaller is brighter, and it can be negative.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`AbsoluteMagnitude`](../wiki/astro.Interface.BodyProperties#absolutemagnitude)

***

### Age\_MY?

> `readonly` `optional` **Age\_MY?**: `number`

Defined in: [src/astro/body-scan.ts:194](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L194)

The star's age, in **millions of years**.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`Age_MY`](../wiki/astro.Interface.BodyProperties#age_my)

***

### AscendingNode?

> `readonly` `optional` **AscendingNode?**: `number`

Defined in: [src/astro/body-scan.ts:165](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L165)

Longitude of the ascending node, in **degrees**.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`AscendingNode`](../wiki/astro.Interface.BodyProperties#ascendingnode)

***

### Atmosphere?

> `readonly` `optional` **Atmosphere?**: `string`

Defined in: [src/astro/body-scan.ts:214](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L214)

The atmosphere as the game describes it in full, e.g.
`"thin sulphur dioxide atmosphere"`. `""` when the body has none.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`Atmosphere`](../wiki/astro.Interface.BodyProperties#atmosphere)

***

### AtmosphereComposition?

> `readonly` `optional` **AtmosphereComposition?**: readonly [`AtmosphereComponent`](../wiki/astro.Interface.AtmosphereComponent)[]

Defined in: [src/astro/body-scan.ts:226](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L226)

What the atmosphere is made of, by percentage.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`AtmosphereComposition`](../wiki/astro.Interface.BodyProperties#atmospherecomposition)

***

### AtmosphereType?

> `readonly` `optional` **AtmosphereType?**: `string`

Defined in: [src/astro/body-scan.ts:224](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L224)

The atmosphere's dominant gas as a bare token, e.g. `"Nitrogen"`,
`"SulphurDioxide"`, `"None"`.

#### Remarks

The token drops the density and temperature that [Atmosphere](../wiki/astro.Interface.BodyProperties#atmosphere)
spells out, so `"thin nitrogen atmosphere"` and `"hot thick nitrogen atmosphere"`
share one `AtmosphereType`. Match on this and read the other for the qualifiers.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`AtmosphereType`](../wiki/astro.Interface.BodyProperties#atmospheretype)

***

### AxialTilt?

> `readonly` `optional` **AxialTilt?**: `number`

Defined in: [src/astro/body-scan.ts:176](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L176)

Axial tilt, in **radians** — the one angle here that is not degrees.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`AxialTilt`](../wiki/astro.Interface.BodyProperties#axialtilt)

***

### BodyID

> `readonly` **BodyID**: `number`

Defined in: [src/astro/body-scan.ts:393](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L393)

The body's id within its system, unique and stable there, with the system's first
star at 0.

#### Remarks

A body has no galaxy-wide id of its own: `SystemAddress` + `BodyID` is the identity
to store and join on. It is also what [BodyParent](../wiki/astro.Interface.BodyParent) entries point at.

***

### BodyName

> `readonly` **BodyName**: `string`

Defined in: [src/astro/body-scan.ts:384](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L384)

The body's in-game name, e.g. `"Synuefe EN-H d11-96 A 1"`.

***

### Composition?

> `readonly` `optional` **Composition?**: [`BodyComposition`](../wiki/astro.Interface.BodyComposition)

Defined in: [src/astro/body-scan.ts:247](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L247)

The body's bulk composition, when the scan resolved it.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`Composition`](../wiki/astro.Interface.BodyProperties#composition)

***

### DistanceFromArrivalLS

> `readonly` **DistanceFromArrivalLS**: `number`

Defined in: [src/astro/body-scan.ts:412](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L412)

Distance from the system's arrival point, in **light-seconds**. The main star reads
`0`.

***

### Eccentricity?

> `readonly` `optional` **Eccentricity?**: `number`

Defined in: [src/astro/body-scan.ts:157](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L157)

Orbital eccentricity, 0 for a circular orbit and approaching 1 for a long ellipse.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`Eccentricity`](../wiki/astro.Interface.BodyProperties#eccentricity)

***

### event?

> `readonly` `optional` **event?**: `string`

Defined in: [src/astro/body-scan.ts:367](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L367)

`"Scan"` when a journal line supplied it.

***

### Landable?

> `readonly` `optional` **Landable?**: `boolean`

Defined in: [src/astro/body-scan.ts:245](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L245)

Whether a ship can land on the body.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`Landable`](../wiki/astro.Interface.BodyProperties#landable)

***

### Luminosity?

> `readonly` `optional` **Luminosity?**: `string`

Defined in: [src/astro/body-scan.ts:196](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L196)

The star's luminosity class, e.g. `"V"`, `"Va"`, `"VI"`.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`Luminosity`](../wiki/astro.Interface.BodyProperties#luminosity)

***

### MassEM?

> `readonly` `optional` **MassEM?**: `number`

Defined in: [src/astro/body-scan.ts:233](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L233)

The body's mass, in **Earth masses**.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`MassEM`](../wiki/astro.Interface.BodyProperties#massem)

***

### Materials?

> `readonly` `optional` **Materials?**: readonly [`SurfaceMaterial`](../wiki/astro.Interface.SurfaceMaterial)[]

Defined in: [src/astro/body-scan.ts:255](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L255)

The materials collectable at the surface, by percentage.

#### Remarks

Written for a landable body. Each `Name` is a journal material symbol that
`getMaterialBySymbol` (`../materials`) resolves.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`Materials`](../wiki/astro.Interface.BodyProperties#materials)

***

### MeanAnomaly?

> `readonly` `optional` **MeanAnomaly?**: `number`

Defined in: [src/astro/body-scan.ts:167](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L167)

Mean anomaly at the moment the body was observed, in **degrees**.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`MeanAnomaly`](../wiki/astro.Interface.BodyProperties#meananomaly)

***

### OrbitalInclination?

> `readonly` `optional` **OrbitalInclination?**: `number`

Defined in: [src/astro/body-scan.ts:159](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L159)

Orbital inclination, in **degrees**.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`OrbitalInclination`](../wiki/astro.Interface.BodyProperties#orbitalinclination)

***

### OrbitalPeriod?

> `readonly` `optional` **OrbitalPeriod?**: `number`

Defined in: [src/astro/body-scan.ts:163](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L163)

Time to complete one orbit, in **seconds**.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`OrbitalPeriod`](../wiki/astro.Interface.BodyProperties#orbitalperiod)

***

### Parents?

> `readonly` `optional` **Parents?**: readonly [`BodyParent`](../wiki/astro.Interface.BodyParent)[]

Defined in: [src/astro/body-scan.ts:420](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L420)

The body's parent chain, nearest first and ending at the system's root — so a moon
reads `[{ Planet: … }, { Star: 0 }]`.

#### Remarks

Absent for a body that orbits nothing, i.e. a single-star system's main star.

***

### Periapsis?

> `readonly` `optional` **Periapsis?**: `number`

Defined in: [src/astro/body-scan.ts:161](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L161)

Argument of periapsis, in **degrees**.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`Periapsis`](../wiki/astro.Interface.BodyProperties#periapsis)

***

### PlanetClass?

> `readonly` `optional` **PlanetClass?**: `string`

Defined in: [src/astro/body-scan.ts:204](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L204)

The body's class, e.g. `"High metal content body"`, `"Icy body"`,
`"Earthlike body"`, `"Water world"`, `"Sudarsky class I gas giant"`. Present only
on a planet's or moon's line.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`PlanetClass`](../wiki/astro.Interface.BodyProperties#planetclass)

***

### Radius?

> `readonly` `optional` **Radius?**: `number`

Defined in: [src/astro/body-scan.ts:261](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L261)

The body's radius, in **metres** — for a star as much as for a planet.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`Radius`](../wiki/astro.Interface.BodyProperties#radius)

***

### ReserveLevel?

> `readonly` `optional` **ReserveLevel?**: `string`

Defined in: [src/astro/body-scan.ts:275](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L275)

How rich the body's rings are, e.g. `"PristineResources"`, `"MajorResources"`,
`"CommonResources"`, `"LowResources"`, `"DepletedResources"` — the game's reserve
levels, each suffixed `Resources`.

#### Remarks

Written only when the body has rings, and it describes those rings rather than the
body itself.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`ReserveLevel`](../wiki/astro.Interface.BodyProperties#reservelevel)

***

### Rings?

> `readonly` `optional` **Rings?**: readonly [`BodyRing`](../wiki/astro.Interface.BodyRing)[]

Defined in: [src/astro/body-scan.ts:265](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L265)

The body's rings and belts, absent when it has none.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`Rings`](../wiki/astro.Interface.BodyProperties#rings)

***

### RotationPeriod?

> `readonly` `optional` **RotationPeriod?**: `number`

Defined in: [src/astro/body-scan.ts:172](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L172)

Time to complete one rotation, in **seconds**. Negative when the body rotates
retrograde.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`RotationPeriod`](../wiki/astro.Interface.BodyProperties#rotationperiod)

***

### ScanType

> `readonly` **ScanType**: `string`

Defined in: [src/astro/body-scan.ts:382](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L382)

How the body was scanned: `"AutoScan"` (passive, on approach or from the discovery
scanner's honk), `"Basic"`, `"Detailed"` (resolved in the FSS or by flying to the
body) or `"NavBeaconDetail"` (read off a populated system's nav beacon).

#### Remarks

This is the field that decides how much of the rest is present. A `"Detailed"` or
`"NavBeaconDetail"` line is the full record; an `"AutoScan"` of a distant body may
carry little more than its identity and orbit.

***

### SemiMajorAxis?

> `readonly` `optional` **SemiMajorAxis?**: `number`

Defined in: [src/astro/body-scan.ts:155](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L155)

Semi-major axis of the body's orbit, in **metres**.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`SemiMajorAxis`](../wiki/astro.Interface.BodyProperties#semimajoraxis)

***

### StarSystem

> `readonly` **StarSystem**: `string`

Defined in: [src/astro/body-scan.ts:395](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L395)

The system's name, e.g. `"Synuefe EN-H d11-96"`.

***

### StarType?

> `readonly` `optional` **StarType?**: `string`

Defined in: [src/astro/body-scan.ts:186](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L186)

The star's spectral class, e.g. `"G"`, `"M"`, `"TTS"` (T Tauri), `"N"` (neutron
star), `"H"` (black hole). Present only on a star's line, and the surest way to
tell one.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`StarType`](../wiki/astro.Interface.BodyProperties#startype)

***

### StellarMass?

> `readonly` `optional` **StellarMass?**: `number`

Defined in: [src/astro/body-scan.ts:190](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L190)

The star's mass, in **solar masses**.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`StellarMass`](../wiki/astro.Interface.BodyProperties#stellarmass)

***

### Subclass?

> `readonly` `optional` **Subclass?**: `number`

Defined in: [src/astro/body-scan.ts:188](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L188)

The spectral subclass, 0–9, hotter at 0.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`Subclass`](../wiki/astro.Interface.BodyProperties#subclass)

***

### SurfaceGravity?

> `readonly` `optional` **SurfaceGravity?**: `number`

Defined in: [src/astro/body-scan.ts:238](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L238)

Surface gravity, in **m/s²** — divide by `9.80665` for the `g` figure the game's
own UI shows.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`SurfaceGravity`](../wiki/astro.Interface.BodyProperties#surfacegravity)

***

### SurfacePressure?

> `readonly` `optional` **SurfacePressure?**: `number`

Defined in: [src/astro/body-scan.ts:243](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L243)

Atmospheric pressure at the surface, in **pascals** — divide by `101325` for
atmospheres. `0` on an airless body.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`SurfacePressure`](../wiki/astro.Interface.BodyProperties#surfacepressure)

***

### SurfaceTemperature?

> `readonly` `optional` **SurfaceTemperature?**: `number`

Defined in: [src/astro/body-scan.ts:263](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L263)

Surface — or, for a star, photospheric — temperature, in **kelvin**.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`SurfaceTemperature`](../wiki/astro.Interface.BodyProperties#surfacetemperature)

***

### SystemAddress

> `readonly` **SystemAddress**: [`SystemAddressInput`](../wiki/astro.TypeAlias.SystemAddressInput)

Defined in: [src/astro/body-scan.ts:407](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L407)

The system's `id64` address.

#### Remarks

Typed as [SystemAddressInput](../wiki/astro.TypeAlias.SystemAddressInput) rather than `number`, so the value survives
however the line was parsed: `JSON.parse` yields a `number`, a lossless parser a
`bigint`, a database column a decimal `string`. All three pass straight into
`decodeSystemAddress`, `ProceduralSystem.fromSystemAddress` and the permit-lock
lookups. Addresses reach bit 55, so a `number` beyond `2^53 - 1` has already been
rounded — those entry points reject one rather than answer for the wrong system.

***

### TerraformState?

> `readonly` `optional` **TerraformState?**: `string`

Defined in: [src/astro/body-scan.ts:209](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L209)

Whether the body's terraforming potential has been realised: `""` when there is
none, `"Terraformable"` when it is a candidate, `"Terraformed"` when it already is.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`TerraformState`](../wiki/astro.Interface.BodyProperties#terraformstate)

***

### TidalLock?

> `readonly` `optional` **TidalLock?**: `boolean`

Defined in: [src/astro/body-scan.ts:178](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L178)

Whether the body keeps one face to its parent.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`TidalLock`](../wiki/astro.Interface.BodyProperties#tidallock)

***

### timestamp?

> `readonly` `optional` **timestamp?**: `string`

Defined in: [src/astro/body-scan.ts:369](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L369)

When the scan happened, ISO 8601 in UTC, e.g. `"2026-08-26T21:04:11Z"`.

***

### Volcanism?

> `readonly` `optional` **Volcanism?**: `string`

Defined in: [src/astro/body-scan.ts:231](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L231)

The body's volcanism as the game describes it, e.g.
`"minor silicate vapour geysers volcanism"`. `""` when the body has none.

#### Inherited from

[`BodyProperties`](../wiki/astro.Interface.BodyProperties).[`Volcanism`](../wiki/astro.Interface.BodyProperties#volcanism)

***

### WasDiscovered

> `readonly` **WasDiscovered**: `boolean`

Defined in: [src/astro/body-scan.ts:424](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L424)

Whether someone had already discovered the body before this scan.

***

### WasFootfalled?

> `readonly` `optional` **WasFootfalled?**: `boolean`

Defined in: [src/astro/body-scan.ts:431](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L431)

Whether someone had already set foot on the body. Written since Odyssey, and only
for a body that can be walked on.

***

### WasMapped

> `readonly` **WasMapped**: `boolean`

Defined in: [src/astro/body-scan.ts:426](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/body-scan.ts#L426)

Whether someone had already surface-mapped the body before this scan.
