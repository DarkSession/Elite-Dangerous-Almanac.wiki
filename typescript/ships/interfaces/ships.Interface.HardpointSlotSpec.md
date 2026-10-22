[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / HardpointSlotSpec

# Interface: HardpointSlotSpec

Defined in: [src/ships/slots.ts:285](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/slots.ts#L285)

One weapon hardpoint in a hull's layout.

## Properties

### name?

> `readonly` `optional` **name?**: `string`

Defined in: [src/ships/slots.ts:299](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/slots.ts#L299)

The mount's own journal slot key, when the numbering rules do not reproduce it
— the Type-8 Transporter's `SmallHardpoint4`, the Caspian Explorer's
out-of-order mediums. Absent when the rules are right; see
[enumerateSlots](../wiki/ships.Function.enumerateSlots) for which hulls carry names and why.

***

### restriction?

> `readonly` `optional` **restriction?**: `"mining"`

Defined in: [src/ships/slots.ts:292](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/slots.ts#L292)

A restriction, if this mount only takes one family of weapons. Only the
Type-11 Prospector has any; see [HardpointRestriction](../wiki/ships.TypeAlias.HardpointRestriction).

***

### size

> `readonly` **size**: `number`

Defined in: [src/ships/slots.ts:287](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/slots.ts#L287)

Mount size (class), `1` Small – `4` Huge.
