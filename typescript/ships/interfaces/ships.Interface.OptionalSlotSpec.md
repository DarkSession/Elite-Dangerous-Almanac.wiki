[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / OptionalSlotSpec

# Interface: OptionalSlotSpec

Defined in: [src/ships/slots.ts:327](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L327)

One optional-internal mount in a hull's layout.

## Properties

### alsoTakes?

> `readonly` `optional` **alsoTakes?**: [`OptionalRestriction`](../wiki/ships.TypeAlias.OptionalRestriction)

Defined in: [src/ships/slots.ts:342](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L342)

A restriction whose reserved modules this unrestricted mount takes in addition to
every ordinary optional module. A module reserved for a `cargo` mount (its
`OutfittingModule.restrictedToSlot` is `'cargo'`) fits a mount with this value.
Only the Copperhead has any: its `Slot02_Size6` and `Slot03_Size5` take the Mk II
Cargo Racks, and its other optional mounts do not.

***

### name?

> `readonly` `optional` **name?**: `string`

Defined in: [src/ships/slots.ts:354](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L354)

The mount's own journal slot key, when the numbering rules do not reproduce it
— the Anaconda's `Slot14_Size1`, the Type-9 Heavy's `Slot00_Size8`, the
Keelback's `Slot03_Size3`. Absent when the rules are right; see
[enumerateSlots](../wiki/ships.Function.enumerateSlots) for which hulls carry names and why.

#### Remarks

**The `_SizeN` in the key may disagree with [OptionalSlotSpec.size](#size)**,
which is always the mount's real class — the Keelback's `Slot03_Size3` names a
size-4 mount. That is Frontier's own text, kept verbatim.

***

### restriction?

> `readonly` `optional` **restriction?**: [`OptionalRestriction`](../wiki/ships.TypeAlias.OptionalRestriction)

Defined in: [src/ships/slots.ts:334](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L334)

A restriction, if this mount only takes one family of modules; see
[OptionalRestriction](../wiki/ships.TypeAlias.OptionalRestriction).

***

### size

> `readonly` **size**: `number`

Defined in: [src/ships/slots.ts:329](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L329)

Slot size (class), 1–8.
