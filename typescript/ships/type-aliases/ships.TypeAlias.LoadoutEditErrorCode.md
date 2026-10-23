[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / LoadoutEditErrorCode

# Type Alias: LoadoutEditErrorCode

> **LoadoutEditErrorCode** = `"immutableSlot"` \| `"requiredSlot"` \| `"incompatibleModule"` \| `"duplicateExclusiveModule"` \| `"moduleLimitExceeded"`

Defined in: [src/ships/ship-loadout.ts:174](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/ships/ship-loadout.ts#L174)

Stable machine-readable reason a [ShipLoadout](../wiki/ships.Class.ShipLoadout) edit was refused. `immutableSlot`
identifies a mount that cannot be changed at all; `requiredSlot` identifies a core or
armour mount that must remain occupied. A required mount can be replaced but not
emptied.
The remaining codes identify an incompatible fit, a duplicate one-per-ship family,
or a module count beyond the build's current allowance.
