[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ModuleFitConstraint

# Type Alias: ModuleFitConstraint

> **ModuleFitConstraint** = `"immutableSlot"` \| `"builtInHullModule"` \| `"armourRequired"` \| `"wrongHullArmour"` \| `"restrictedHull"` \| `"restrictedMount"` \| `"wrongCoreType"` \| `"hardpointRequired"` \| `"utilityRequired"` \| `"optionalInternalRequired"` \| `"coreModuleInOptionalSlot"` \| `"oversized"` \| `"exactSizeRequired"` \| `"unknownConstraint"`

Defined in: [src/ships/loadout-validation.ts:58](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/loadout-validation.ts#L58)

Stable machine-readable constraint behind an `incompatibleModule` issue.

`builtInHullModule` is the only one that does not depend on the mount: the cargo hatch
comes with the hull and goes in no mount an editor can set.
