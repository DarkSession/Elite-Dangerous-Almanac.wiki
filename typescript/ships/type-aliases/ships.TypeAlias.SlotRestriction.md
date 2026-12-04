[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / SlotRestriction

# Type Alias: SlotRestriction

> **SlotRestriction** = [`HardpointRestriction`](../wiki/ships.TypeAlias.HardpointRestriction) \| [`OptionalRestriction`](../wiki/ships.TypeAlias.OptionalRestriction)

Defined in: [src/ships/slots.ts:85](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/typescript/src/ships/slots.ts#L85)

A restriction limiting which modules a slot accepts — every value either kind of
restricted mount can carry.

## Remarks

A [BuildSlot](../wiki/ships.TypeAlias.BuildSlot) is discriminated by `kind`: a `hardpoint` only carries a
[HardpointRestriction](../wiki/ships.TypeAlias.HardpointRestriction), an `optional` only an [OptionalRestriction](../wiki/ships.TypeAlias.OptionalRestriction), and
a `core` carries no restriction. Checking `slot.kind` narrows these fields.

The list is complete. No hardpoint is restricted to one *mount* (fixed, gimballed or
turret), and no utility mount is restricted.

The journal spells two of these differently from the value: `vesselHangar` mounts
are named `FighterBay01`, and
`planetaryApproachSuite` is the only one whose key carries no number.
