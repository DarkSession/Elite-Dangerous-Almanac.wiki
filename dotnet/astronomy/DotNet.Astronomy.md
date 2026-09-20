[EliteDangerousAlmanac](../wiki/DotNet.API) / Astronomy

# Astronomy

Astrophysical data and calculations for the Elite Dangerous galaxy.

**Start with
[ProceduralSystem](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Astronomy.Class.ProceduralSystem)**
— it composes the pieces below into one immutable value: a name and its system address
either way round, the sector, the mass code and the regions the game names by hand. Reach
for an individual calculation when you want just one.

**A note on the word "region".** It means four different things here, and the types are
kept apart so they cannot be confused:

- *procedural sector* —
  [SectorName](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Astronomy.Class.SectorName),
  the boxel grid's own name for a cube of space.
- *naming-region origin* —
  [NamingRegionOrigins](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Astronomy.Class.NamingRegionOrigins),
  a sector's corner, which is what a system address is measured from.
- *hand-authored region* —
  [HandAuthoredRegions](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Astronomy.Class.HandAuthoredRegions)
  — the Pleiades, the Coalsack and the rest, whose names the game writes over the
  generator's.
- *galactic codex region* —
  [CodexRegionMap](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Astronomy.Class.CodexRegionMap),
  one of the 42 zones the codex counts. Its map geometry is large, so it is a lookup of
  its own and a caller that wants a name never loads it.

None of those is the **nebula catalogue** — the nebulae themselves, and where they are:
[NebulaCatalogue](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Astronomy.Class.NebulaCatalogue).

**Bodies arrive as the journal writes them.**
[BodyScanEvent](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Astronomy.Record.BodyScanEvent)
is the game's `Scan` line, and
[BodyPhysics](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Astronomy.Class.BodyPhysics),
[BodyOrbit](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Astronomy.Class.BodyOrbit),
[BodyRings](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Astronomy.Class.BodyRings)
and
[StarPhysics](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Astronomy.Class.StarPhysics)
read one. A scan states one line of figures, so a calculation over a field the scan did not
write answers `null` rather than guessing.

## Classes

- [BodyOrbit](../wiki/DotNet.Astronomy.Class.BodyOrbit)
- [BodyPhysics](../wiki/DotNet.Astronomy.Class.BodyPhysics)
- [BodyRings](../wiki/DotNet.Astronomy.Class.BodyRings)
- [CodexRegionMap](../wiki/DotNet.Astronomy.Class.CodexRegionMap)
- [CodexRegions](../wiki/DotNet.Astronomy.Class.CodexRegions)
- [GalaxyGrid](../wiki/DotNet.Astronomy.Class.GalaxyGrid)
- [HandAuthoredRegions](../wiki/DotNet.Astronomy.Class.HandAuthoredRegions)
- [MassCode](../wiki/DotNet.Astronomy.Class.MassCode)
- [NamingRegionOrigins](../wiki/DotNet.Astronomy.Class.NamingRegionOrigins)
- [NebulaCatalogue](../wiki/DotNet.Astronomy.Class.NebulaCatalogue)
- [PermitLocks](../wiki/DotNet.Astronomy.Class.PermitLocks)
- [ProceduralSystem](../wiki/DotNet.Astronomy.Class.ProceduralSystem)
- [SectorName](../wiki/DotNet.Astronomy.Class.SectorName)
- [StarPhysics](../wiki/DotNet.Astronomy.Class.StarPhysics)
- [SystemAddress](../wiki/DotNet.Astronomy.Class.SystemAddress)
- [SystemName](../wiki/DotNet.Astronomy.Class.SystemName)

## Records

- [AbsoluteBoxel](../wiki/DotNet.Astronomy.Record.AbsoluteBoxel)
- [AtmosphereComponent](../wiki/DotNet.Astronomy.Record.AtmosphereComponent)
- [BodyComposition](../wiki/DotNet.Astronomy.Record.BodyComposition)
- [BodyParent](../wiki/DotNet.Astronomy.Record.BodyParent)
- [BodyProperties](../wiki/DotNet.Astronomy.Record.BodyProperties)
- [BodyRing](../wiki/DotNet.Astronomy.Record.BodyRing)
- [BodyScanEvent](../wiki/DotNet.Astronomy.Record.BodyScanEvent)
- [BoxelCodexRegion](../wiki/DotNet.Astronomy.Record.BoxelCodexRegion)
- [BoxelLetters](../wiki/DotNet.Astronomy.Record.BoxelLetters)
- [CodexRegion](../wiki/DotNet.Astronomy.Record.CodexRegion)
- [CodexRegionBounds](../wiki/DotNet.Astronomy.Record.CodexRegionBounds)
- [DecodedSystemAddress](../wiki/DotNet.Astronomy.Record.DecodedSystemAddress)
- [GalacticPlanePosition](../wiki/DotNet.Astronomy.Record.GalacticPlanePosition)
- [GalacticPosition](../wiki/DotNet.Astronomy.Record.GalacticPosition)
- [HandAuthoredRegion](../wiki/DotNet.Astronomy.Record.HandAuthoredRegion)
- [HandAuthoredSphere](../wiki/DotNet.Astronomy.Record.HandAuthoredSphere)
- [MassStabilityAssessment](../wiki/DotNet.Astronomy.Record.MassStabilityAssessment)
- [NamingRegionOrigin](../wiki/DotNet.Astronomy.Record.NamingRegionOrigin)
- [Nebula](../wiki/DotNet.Astronomy.Record.Nebula)
- [NebulaNearby](../wiki/DotNet.Astronomy.Record.NebulaNearby)
- [OrbitExtents](../wiki/DotNet.Astronomy.Record.OrbitExtents)
- [PermitLock](../wiki/DotNet.Astronomy.Record.PermitLock)
- [PermitLockedSystem](../wiki/DotNet.Astronomy.Record.PermitLockedSystem)
- [RingDynamics](../wiki/DotNet.Astronomy.Record.RingDynamics)
- [RocheLimits](../wiki/DotNet.Astronomy.Record.RocheLimits)
- [SectorGridPosition](../wiki/DotNet.Astronomy.Record.SectorGridPosition)
- [SpinOrbitResonance](../wiki/DotNet.Astronomy.Record.SpinOrbitResonance)
- [SurfaceMaterial](../wiki/DotNet.Astronomy.Record.SurfaceMaterial)
- [SystemNameParts](../wiki/DotNet.Astronomy.Record.SystemNameParts)

## Enumerations

- [EccentricityClass](../wiki/DotNet.Astronomy.Enumeration.EccentricityClass)
- [MassStabilityLimit](../wiki/DotNet.Astronomy.Enumeration.MassStabilityLimit)
- [MassStabilitySeverity](../wiki/DotNet.Astronomy.Enumeration.MassStabilitySeverity)
- [NebulaType](../wiki/DotNet.Astronomy.Enumeration.NebulaType)
- [NeutronStarClass](../wiki/DotNet.Astronomy.Enumeration.NeutronStarClass)
- [PermitLockKind](../wiki/DotNet.Astronomy.Enumeration.PermitLockKind)
