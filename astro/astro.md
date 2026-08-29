[@elite-dangerous-almanac/core](../wiki/modules) / astro

# astro

Astrophysical data and calculations for the Elite Dangerous galaxy.

This entry point re-exports the astro feature area's general API. Every symbol here
is also reachable from its own module, so bundlers can drop anything you do not use.
The 42-region coordinate lookup stays on `./codex-region-lookup`: its map geometry is
large enough that native ESM and namespace consumers must opt into it explicitly.

**Start with [ProceduralSystem](../wiki/astro.Class.ProceduralSystem)** — it composes the pieces below into one
immutable handle (name ⇄ `id64`, sector, mass code, hand-authored regions). Drop
to the individual functions when you need just one calculation.

**A note on the word "region".** It means four different things here; the
exports are grouped to keep them apart:
- *procedural sector* — [sectorNameFromGridPosition](../wiki/astro.Function.sectorNameFromGridPosition) & co. (the boxel grid name).
- *naming-region origin* — [resolveNamingRegionOrigin](../wiki/astro.Function.resolveNamingRegionOrigin) (a sector's corner, for `id64`).
- *hand-authored region* — [findHandAuthoredRegionAt](../wiki/astro.Function.findHandAuthoredRegionAt) (Pleiades, Coalsack, …).
- *galactic codex region* —
  [findCodexRegionAt](../wiki/astro.codex-region-lookup.Function.findCodexRegionAt) (one of the 42 codex zones).

None of those is the **nebula catalogue** — the nebulae themselves, and where
they are: [nearestNebulae](../wiki/astro.Function.nearestNebulae) & co. over [REAL\_NEBULAE](../wiki/astro.Variable.REAL_NEBULAE),
[PROCGEN\_NEBULAE](../wiki/astro.Variable.PROCGEN_NEBULAE), and — on their own subpaths, so importing one never bundles
the rest — [PLANETARY\_NEBULAE](../wiki/astro.nebulae-planetary.Variable.PLANETARY_NEBULAE) and
[ALL\_NEBULAE](../wiki/astro.nebulae-all.Variable.ALL_NEBULAE).

**Bodies arrive as the journal writes them.** [BodyScanEvent](../wiki/astro.Interface.BodyScanEvent) is the game's `Scan`
event typed field for field — the record every journal reader, EDDN relay and body
database already speaks — so a parsed line is already the right type and needs no
adapter. Its `SystemAddress` is the same [SystemAddressInput](../wiki/astro.TypeAlias.SystemAddressInput) every address entry
point takes.

**The body calculations read [BodyProperties](../wiki/astro.Interface.BodyProperties), the physical half of that.** A
`BodyScanEvent` is one, so a parsed line goes straight in; so does a record rebuilt from
a database, because none of the journal's bookkeeping — `event`, `BodyID`, the discovery
flags — is required. They work in the journal's own units and answer `null` rather than
guess: [bulkDensity](../wiki/astro.Function.bulkDensity) and [rocheLimits](../wiki/astro.Function.rocheLimits) on `./body-physics`,
[orbitExtents](../wiki/astro.Function.orbitExtents) and [spinOrbitResonance](../wiki/astro.Function.spinOrbitResonance) on `./body-orbit`,
[ringDynamics](../wiki/astro.Function.ringDynamics) on `./body-rings`, [classifyNeutronStar](../wiki/astro.Function.classifyNeutronStar) and
[mainSequenceLifetime](../wiki/astro.Function.mainSequenceLifetime) on `./star-physics`. A calculation comparing a body with
the one it orbits takes both, since a scan names its parent only by `BodyID`.

**Coordinate spaces have different shapes.**
[GalacticPosition](../wiki/astro.Interface.GalacticPosition) is `{x, y, z}` in light-years with Sol at the origin — what the journal,
EDSM and Spansh report, and what [findHandAuthoredRegionAt](../wiki/astro.Function.findHandAuthoredRegionAt) and
[nearestNebulae](../wiki/astro.Function.nearestNebulae) take.
[SectorGridPosition](../wiki/astro.Interface.SectorGridPosition) uses `{sectorX, sectorY, sectorZ}` integer indices on the
1280 ly naming grid, which is what [sectorNameFromGridPosition](../wiki/astro.Function.sectorNameFromGridPosition) takes. The
distinct axis names prevent accidentally passing light-years as sector indices.
Convert a real position with [sectorGridPositionFromGalacticPosition](../wiki/astro.Function.sectorGridPositionFromGalacticPosition) (or go
straight to [sectorNameFromGalacticPosition](../wiki/astro.Function.sectorNameFromGalacticPosition)).

[findCodexRegionAt](../wiki/astro.codex-region-lookup.Function.findCodexRegionAt) reads only
`{x, z}`, because the region map is an X/Z projection; it takes a `GalacticPosition`
as it comes and ignores the `y`.

**Permit locks** are six similarly-named lookups; [permitLockForSystemName](../wiki/astro.Function.permitLockForSystemName)
is the one to start from (it answers for both kinds of lock, from a name alone).

## Examples

Start here: a name in, an `id64` out, and back again.

```ts
import { ProceduralSystem } from '@elite-dangerous-almanac/core/astro/procedural-system';

const system = ProceduralSystem.fromName('Synuefe EN-H d11-96');
system?.systemAddress; // -> 3309179996515n
system?.namingRegionName; // -> 'Synuefe'
system?.massCode; // -> 'd'

ProceduralSystem.fromSystemAddress(3309179996515n).name; // -> 'Synuefe EN-H d11-96'
```

`fromName` returns `null` for a string that is not a procedural name — Sol and the
other hand-named systems are deliberately outside this type.

The four meanings of "region", all answered for one position — the Pleiades. They
disagree, which is the point: each names a different thing.

```ts
import { sectorNameFromGalacticPosition } from '@elite-dangerous-almanac/core/astro/galaxy-grid';
import { resolveNamingRegionOrigin } from '@elite-dangerous-almanac/core/astro/naming-region-origins';
import { findHandAuthoredRegionAt } from '@elite-dangerous-almanac/core/astro/hand-authored-regions';
import { findCodexRegionAt } from '@elite-dangerous-almanac/core/astro/codex-region-lookup';

const position = { x: -81.625, y: -151.3125, z: -376.0625 };

sectorNameFromGalacticPosition(position); // -> 'Synuefai'          procedural sector
findHandAuthoredRegionAt(position)?.name; // -> 'Pleiades Sector'   hand-authored region
findCodexRegionAt(position)?.name; // -> 'Inner Orion Spur'  codex region
resolveNamingRegionOrigin('Synuefai')?.x0; // -> 1556480            naming-region origin
```

And the nebula catalogue, which is none of those — it answers "what is *near* here":

```ts
import { nearestNebulae } from '@elite-dangerous-almanac/core/astro/nebulae';
import { REAL_NEBULAE } from '@elite-dangerous-almanac/core/astro/nebulae-real';

const position = { x: -81.625, y: -151.3125, z: -376.0625 };

nearestNebulae(position, REAL_NEBULAE, 2).map((n) => [n.name, n.distanceLy]);
// -> [['Pleiades', 32.74…], ['Taurus Dark Region', 91.07…]]
```

The catalogue argument is required here rather than defaulted: `ALL_NEBULAE` is
~432 KiB, so importing it must be your decision.

The two coordinate spaces, side by side. Light-years and sector indices are both
three numbers, so the axis names are what stop you mixing them up.

```ts
import { sectorGridPositionFromGalacticPosition } from '@elite-dangerous-almanac/core/astro/galaxy-grid';
import { sectorNameFromGridPosition } from '@elite-dangerous-almanac/core/astro/sector-name';

// GalacticPosition: light-years from Sol — what a journal or EDSM gives you.
const position = { x: -81.625, y: -151.3125, z: -376.0625 };

// SectorGridPosition: integer indices on the 1280 ly naming grid.
const grid = sectorGridPositionFromGalacticPosition(position);
grid; // -> { sectorX: 38, sectorY: 31, sectorZ: 18 }

sectorNameFromGridPosition(grid); // -> 'Synuefai'
```

Permit locks come in two kinds, and one lookup answers for both from a name alone.

```ts
import { permitLockForSystemName } from '@elite-dangerous-almanac/core/astro/permit-locks';

permitLockForSystemName('Sol')?.kind; // -> 'system'   individually locked
permitLockForSystemName('Col 70 Sector AB-C d1-23')?.kind; // -> 'region'   the whole region is locked
permitLockForSystemName('Synuefe EN-H d11-96'); // -> null       not locked at all
```

Bodies: a journal `Scan` line goes in as it comes, and each calculation reads only the
fields it needs — so a record with just a mass and a radius works too.

```ts
import { bulkDensity, rocheLimits } from '@elite-dangerous-almanac/core/astro/body-physics';
import { orbitExtents } from '@elite-dangerous-almanac/core/astro/body-orbit';

const moon = { MassEM: 0.0123, Radius: 1_737_400, SemiMajorAxis: 3.844e8, Eccentricity: 0.0549 };
const earth = { MassEM: 1, Radius: 6_371_000 };

bulkDensity(moon); // -> 3343.7…
orbitExtents(moon)?.periapsis; // -> 363296440
rocheLimits(moon, earth)?.rigid; // -> 9483500.2…
```

## Classes

- [ProceduralSystem](../wiki/astro.Class.ProceduralSystem)

## Interfaces

- [AbsoluteBoxel](../wiki/astro.Interface.AbsoluteBoxel)
- [AtmosphereComponent](../wiki/astro.Interface.AtmosphereComponent)
- [BodyComposition](../wiki/astro.Interface.BodyComposition)
- [BodyParent](../wiki/astro.Interface.BodyParent)
- [BodyProperties](../wiki/astro.Interface.BodyProperties)
- [BodyRing](../wiki/astro.Interface.BodyRing)
- [BodyScanEvent](../wiki/astro.Interface.BodyScanEvent)
- [BoxelLetters](../wiki/astro.Interface.BoxelLetters)
- [CodexRegion](../wiki/astro.Interface.CodexRegion)
- [CodexRegionBounds](../wiki/astro.Interface.CodexRegionBounds)
- [DecodedAddress](../wiki/astro.Interface.DecodedAddress)
- [GalacticPlanePosition](../wiki/astro.Interface.GalacticPlanePosition)
- [GalacticPosition](../wiki/astro.Interface.GalacticPosition)
- [HandAuthoredRegion](../wiki/astro.Interface.HandAuthoredRegion)
- [HandAuthoredSphere](../wiki/astro.Interface.HandAuthoredSphere)
- [IsProceduralSystemNameOptions](../wiki/astro.Interface.IsProceduralSystemNameOptions)
- [MassStabilityAssessment](../wiki/astro.Interface.MassStabilityAssessment)
- [NamingRegionOrigin](../wiki/astro.Interface.NamingRegionOrigin)
- [Nebula](../wiki/astro.Interface.Nebula)
- [NebulaWithDistance](../wiki/astro.Interface.NebulaWithDistance)
- [OrbitExtents](../wiki/astro.Interface.OrbitExtents)
- [PermitLockedSystem](../wiki/astro.Interface.PermitLockedSystem)
- [RingDynamics](../wiki/astro.Interface.RingDynamics)
- [RocheLimits](../wiki/astro.Interface.RocheLimits)
- [SectorGridPosition](../wiki/astro.Interface.SectorGridPosition)
- [SpinOrbitResonance](../wiki/astro.Interface.SpinOrbitResonance)
- [SurfaceMaterial](../wiki/astro.Interface.SurfaceMaterial)
- [SystemNameParts](../wiki/astro.Interface.SystemNameParts)

## Type Aliases

- [EccentricityClass](../wiki/astro.TypeAlias.EccentricityClass)
- [MassStabilityLimit](../wiki/astro.TypeAlias.MassStabilityLimit)
- [NebulaType](../wiki/astro.TypeAlias.NebulaType)
- [NeutronStarClass](../wiki/astro.TypeAlias.NeutronStarClass)
- [PermitLock](../wiki/astro.TypeAlias.PermitLock)
- [SystemAddressInput](../wiki/astro.TypeAlias.SystemAddressInput)

## Variables

- [BASE\_BOXEL\_LY](../wiki/astro.Variable.BASE_BOXEL_LY)
- [CHANDRASEKHAR\_LIMIT\_SOLAR\_MASSES](../wiki/astro.Variable.CHANDRASEKHAR_LIMIT_SOLAR_MASSES)
- [CODEX\_REGIONS](../wiki/astro.Variable.CODEX_REGIONS)
- [GALAXY\_ORIGIN](../wiki/astro.Variable.GALAXY_ORIGIN)
- [GRAVITATIONAL\_CONSTANT](../wiki/astro.Variable.GRAVITATIONAL_CONSTANT)
- [HAND\_AUTHORED\_REGIONS](../wiki/astro.Variable.HAND_AUTHORED_REGIONS)
- [KG\_PER\_EARTH\_MASS](../wiki/astro.Variable.KG_PER_EARTH_MASS)
- [KG\_PER\_SOLAR\_MASS](../wiki/astro.Variable.KG_PER_SOLAR_MASS)
- [MASS\_CODE\_COUNT](../wiki/astro.Variable.MASS_CODE_COUNT)
- [NEUTRON\_STAR\_MASS\_DROP\_OFF\_SOLAR\_MASSES](../wiki/astro.Variable.NEUTRON_STAR_MASS_DROP_OFF_SOLAR_MASSES)
- [PERMIT\_LOCKED\_REGIONS](../wiki/astro.Variable.PERMIT_LOCKED_REGIONS)
- [PERMIT\_LOCKED\_SYSTEMS](../wiki/astro.Variable.PERMIT_LOCKED_SYSTEMS)
- [PROCGEN\_NEBULAE](../wiki/astro.Variable.PROCGEN_NEBULAE)
- [REAL\_NEBULAE](../wiki/astro.Variable.REAL_NEBULAE)
- [RING\_NOMINAL\_RADIUS\_FRACTION](../wiki/astro.Variable.RING_NOMINAL_RADIUS_FRACTION)
- [SECTOR\_EDGE\_LY](../wiki/astro.Variable.SECTOR_EDGE_LY)
- [SECTOR\_INTERNAL\_SIZE](../wiki/astro.Variable.SECTOR_INTERNAL_SIZE)
- [SOLAR\_RADIUS](../wiki/astro.Variable.SOLAR_RADIUS)
- [SPEED\_OF\_LIGHT](../wiki/astro.Variable.SPEED_OF_LIGHT)
- [TOV\_LIMIT\_SOLAR\_MASSES](../wiki/astro.Variable.TOV_LIMIT_SOLAR_MASSES)
- [VISIBLE\_RING\_MAX\_WIDTH](../wiki/astro.Variable.VISIBLE_RING_MAX_WIDTH)
- [VISIBLE\_RING\_MIN\_SURFACE\_DENSITY](../wiki/astro.Variable.VISIBLE_RING_MIN_SURFACE_DENSITY)

## Functions

- [absoluteBolometricMagnitude](../wiki/astro.Function.absoluteBolometricMagnitude)
- [absoluteBoxelToBoxelCode](../wiki/astro.Function.absoluteBoxelToBoxelCode)
- [assessMassStability](../wiki/astro.Function.assessMassStability)
- [bodyMass](../wiki/astro.Function.bodyMass)
- [boxelCodeToAbsoluteBoxel](../wiki/astro.Function.boxelCodeToAbsoluteBoxel)
- [boxelCodeToLetters](../wiki/astro.Function.boxelCodeToLetters)
- [boxelEdgeLy](../wiki/astro.Function.boxelEdgeLy)
- [boxelInternalSize](../wiki/astro.Function.boxelInternalSize)
- [bulkDensity](../wiki/astro.Function.bulkDensity)
- [canonicalizeSectorName](../wiki/astro.Function.canonicalizeSectorName)
- [canonicalizeSystemName](../wiki/astro.Function.canonicalizeSystemName)
- [classifyEccentricity](../wiki/astro.Function.classifyEccentricity)
- [classifyNeutronStar](../wiki/astro.Function.classifyNeutronStar)
- [decodeModSystemAddress](../wiki/astro.Function.decodeModSystemAddress)
- [decodeSystemAddress](../wiki/astro.Function.decodeSystemAddress)
- [encodeModSystemAddress](../wiki/astro.Function.encodeModSystemAddress)
- [encodeSystemAddress](../wiki/astro.Function.encodeSystemAddress)
- [equatorialVelocity](../wiki/astro.Function.equatorialVelocity)
- [findHandAuthoredRegionAt](../wiki/astro.Function.findHandAuthoredRegionAt)
- [formatSystemName](../wiki/astro.Function.formatSystemName)
- [getCodexRegion](../wiki/astro.Function.getCodexRegion)
- [getCodexRegionByName](../wiki/astro.Function.getCodexRegionByName)
- [getHandAuthoredRegionOrigin](../wiki/astro.Function.getHandAuthoredRegionOrigin)
- [getNebulaByName](../wiki/astro.Function.getNebulaByName)
- [hillRadius](../wiki/astro.Function.hillRadius)
- [isInvisibleRing](../wiki/astro.Function.isInvisibleRing)
- [isPermitLockedRegionName](../wiki/astro.Function.isPermitLockedRegionName)
- [isPermitLockedSystemName](../wiki/astro.Function.isPermitLockedSystemName)
- [isProceduralSystemName](../wiki/astro.Function.isProceduralSystemName)
- [lettersToBoxelCode](../wiki/astro.Function.lettersToBoxelCode)
- [mainSequenceLifetime](../wiki/astro.Function.mainSequenceLifetime)
- [massCodeToSizeClass](../wiki/astro.Function.massCodeToSizeClass)
- [nearestNebulae](../wiki/astro.Function.nearestNebulae)
- [nebulaeWithin](../wiki/astro.Function.nebulaeWithin)
- [orbitExtents](../wiki/astro.Function.orbitExtents)
- [parseSystemName](../wiki/astro.Function.parseSystemName)
- [permitLockedRegionForSystemName](../wiki/astro.Function.permitLockedRegionForSystemName)
- [permitLockedSystemForAddress](../wiki/astro.Function.permitLockedSystemForAddress)
- [permitLockedSystemForName](../wiki/astro.Function.permitLockedSystemForName)
- [permitLockForSystemName](../wiki/astro.Function.permitLockForSystemName)
- [primaryAngularDiameter](../wiki/astro.Function.primaryAngularDiameter)
- [resolveNamingRegionOrigin](../wiki/astro.Function.resolveNamingRegionOrigin)
- [ringDynamics](../wiki/astro.Function.ringDynamics)
- [ringParticleDensity](../wiki/astro.Function.ringParticleDensity)
- [ringRocheLimits](../wiki/astro.Function.ringRocheLimits)
- [ringSurfaceDensity](../wiki/astro.Function.ringSurfaceDensity)
- [rocheLimits](../wiki/astro.Function.rocheLimits)
- [rocheLimitsForDensity](../wiki/astro.Function.rocheLimitsForDensity)
- [schwarzschildRadius](../wiki/astro.Function.schwarzschildRadius)
- [sectorGridPositionFromGalacticPosition](../wiki/astro.Function.sectorGridPositionFromGalacticPosition)
- [sectorGridPositionFromName](../wiki/astro.Function.sectorGridPositionFromName)
- [sectorNameFromGalacticPosition](../wiki/astro.Function.sectorNameFromGalacticPosition)
- [sectorNameFromGridPosition](../wiki/astro.Function.sectorNameFromGridPosition)
- [sizeClassToMassCode](../wiki/astro.Function.sizeClassToMassCode)
- [spinOrbitResonance](../wiki/astro.Function.spinOrbitResonance)
- [toSystemAddress](../wiki/astro.Function.toSystemAddress)
- [tryToSystemAddress](../wiki/astro.Function.tryToSystemAddress)
