[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / LoadoutIssueCode

# Type Alias: LoadoutIssueCode

> **LoadoutIssueCode** = `"duplicateSlot"` \| `"unknownSlot"` \| `"missingRequiredSlot"` \| `"incompatibleModule"` \| `"duplicateExclusiveModule"` \| `"moduleLimitExceeded"` \| `"thrusterMassExceeded"`

Defined in: [src/ships/loadout-validation.ts:28](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/loadout-validation.ts#L28)

Stable machine-readable reason a loadout is invalid or incomplete.

## Remarks

`duplicateSlot` and `missingRequiredSlot` only ever come from calling
[validateLoadout](../wiki/ships.Function.validateLoadout) directly on a module list you assembled yourself. A
`ShipLoadout` reports neither: it is keyed by slot and `fromLoadout` throws a
`TypeError` on a duplicate, and every build fills its fixed mounts from the hull
defaults. Switch on them when you validate your own list; skip them for a build.

`thrusterMassExceeded` is the one code that reads a figure rather than the structure,
so it is reported only when the input states both a
[LoadoutValidationInput.mass](../wiki/ships.Interface.LoadoutValidationInput#mass) and the fitted thrusters'
[ValidationModule.thrusterMaxMass](../wiki/ships.Interface.ValidationModule#thrustermaxmass). A build supplies both.
