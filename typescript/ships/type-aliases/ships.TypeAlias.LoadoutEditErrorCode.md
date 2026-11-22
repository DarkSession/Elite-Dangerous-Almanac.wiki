[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / LoadoutEditErrorCode

# Type Alias: LoadoutEditErrorCode

> **LoadoutEditErrorCode** = `"immutableSlot"` \| `"requiredSlot"` \| `"incompatibleModule"` \| `"duplicateExclusiveModule"` \| `"moduleLimitExceeded"`

Defined in: [src/ships/ship-loadout.ts:174](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/ship-loadout.ts#L174)

Stable machine-readable reason a [ShipLoadout](../wiki/ships.Class.ShipLoadout) edit was refused. `immutableSlot`
identifies a mount that cannot be changed at all; `requiredSlot` identifies a core or
armour mount that must remain occupied. A required mount can be replaced but not
emptied.
The remaining codes identify an incompatible fit, a duplicate one-per-ship family,
or a module count beyond the build's current allowance.
