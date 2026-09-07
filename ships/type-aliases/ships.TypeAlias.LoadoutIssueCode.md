[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / LoadoutIssueCode

# Type Alias: LoadoutIssueCode

> **LoadoutIssueCode** = `"duplicateSlot"` \| `"unknownSlot"` \| `"missingRequiredSlot"` \| `"incompatibleModule"` \| `"duplicateExclusiveModule"` \| `"moduleLimitExceeded"` \| `"thrusterMassExceeded"`

Defined in: [src/ships/loadout-validation.ts:28](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/ships/loadout-validation.ts#L28)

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
