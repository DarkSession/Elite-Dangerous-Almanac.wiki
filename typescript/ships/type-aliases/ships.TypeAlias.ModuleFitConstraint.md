[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ModuleFitConstraint

# Type Alias: ModuleFitConstraint

> **ModuleFitConstraint** = `"immutableSlot"` \| `"builtInHullModule"` \| `"unfittable"` \| `"armourRequired"` \| `"wrongHullArmour"` \| `"restrictedHull"` \| `"restrictedMount"` \| `"wrongCoreType"` \| `"hardpointRequired"` \| `"utilityRequired"` \| `"optionalInternalRequired"` \| `"coreModuleInOptionalSlot"` \| `"oversized"` \| `"exactSizeRequired"` \| `"unknownConstraint"`

Defined in: [src/ships/loadout-validation.ts:59](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/loadout-validation.ts#L59)

Stable machine-readable constraint behind an `incompatibleModule` issue.

`builtInHullModule` and `unfittable` are the two that do not depend on the mount. The
cargo hatch comes with the hull and goes in no mount an editor can set. An `unfittable`
module (`OutfittingModule.unfittable`) is one the game fits to no mount.
