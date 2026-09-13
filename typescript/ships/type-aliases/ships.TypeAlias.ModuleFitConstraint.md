[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ModuleFitConstraint

# Type Alias: ModuleFitConstraint

> **ModuleFitConstraint** = `"immutableSlot"` \| `"builtInHullModule"` \| `"armourRequired"` \| `"wrongHullArmour"` \| `"restrictedHull"` \| `"restrictedMount"` \| `"wrongCoreType"` \| `"hardpointRequired"` \| `"utilityRequired"` \| `"optionalInternalRequired"` \| `"coreModuleInOptionalSlot"` \| `"oversized"` \| `"unknownConstraint"`

Defined in: [src/ships/loadout-validation.ts:58](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/902a5c03a6268e789d9747e1eadc6bdb76e0aeff/typescript/src/ships/loadout-validation.ts#L58)

Stable machine-readable constraint behind an `incompatibleModule` issue.

`builtInHullModule` is the only one that does not depend on the mount: the cargo hatch
comes with the hull and goes in no mount an editor can set.
