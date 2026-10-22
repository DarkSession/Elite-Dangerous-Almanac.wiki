[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / OptionalSlotSpec

# Interface: OptionalSlotSpec

Defined in: [src/ships/slots.ts:324](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/slots.ts#L324)

One optional-internal mount in a hull's layout.

## Properties

### name?

> `readonly` `optional` **name?**: `string`

Defined in: [src/ships/slots.ts:343](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/slots.ts#L343)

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

Defined in: [src/ships/slots.ts:331](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/slots.ts#L331)

A restriction, if this mount only takes one family of modules; see
[OptionalRestriction](../wiki/ships.TypeAlias.OptionalRestriction).

***

### size

> `readonly` **size**: `number`

Defined in: [src/ships/slots.ts:326](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/slots.ts#L326)

Slot size (class), 1–8.
