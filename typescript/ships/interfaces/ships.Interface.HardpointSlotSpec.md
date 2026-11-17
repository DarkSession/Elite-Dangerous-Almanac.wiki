[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / HardpointSlotSpec

# Interface: HardpointSlotSpec

Defined in: [src/ships/slots.ts:298](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/slots.ts#L298)

One weapon hardpoint in a hull's layout.

## Properties

### alsoTakes?

> `readonly` `optional` **alsoTakes?**: `"mining"`

Defined in: [src/ships/slots.ts:313](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/slots.ts#L313)

A restriction whose reserved modules this unrestricted mount takes in addition to
every weapon. A module reserved for a `mining` mount (its
`OutfittingModule.restrictedToSlot` is `'mining'`) fits a mount with this value.
Only the Anaconda Mk II has any: its `LargeHardpoint3` and `LargeHardpoint4` take
the Mining Volley Repeater, and its other hardpoints do not.

***

### name?

> `readonly` `optional` **name?**: `string`

Defined in: [src/ships/slots.ts:320](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/slots.ts#L320)

The mount's own journal slot key, when the numbering rules do not reproduce it
— the Type-8 Transporter's `SmallHardpoint4`, the Caspian Explorer's
out-of-order mediums. Absent when the rules are right; see
[enumerateSlots](../wiki/ships.Function.enumerateSlots) for which hulls carry names and why.

***

### restriction?

> `readonly` `optional` **restriction?**: `"mining"`

Defined in: [src/ships/slots.ts:305](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/slots.ts#L305)

A restriction, if this mount only takes one family of weapons. Only the
Type-11 Prospector has any; see [HardpointRestriction](../wiki/ships.TypeAlias.HardpointRestriction).

***

### size

> `readonly` **size**: `number`

Defined in: [src/ships/slots.ts:300](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/slots.ts#L300)

Mount size (class), `1` Small – `4` Huge.
