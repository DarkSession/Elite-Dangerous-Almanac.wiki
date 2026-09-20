[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ParsedSlot

# Interface: ParsedSlot

Defined in: [src/ships/slots.ts:348](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/slots.ts#L348)

What a journal slot key says about the mount, as [parseSlotName](../wiki/ships.Function.parseSlotName) reads it.

## Properties

### core?

> `readonly` `optional` **core?**: [`CoreSlotType`](../wiki/ships.TypeAlias.CoreSlotType)

Defined in: [src/ships/slots.ts:371](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/slots.ts#L371)

For a core key, the core function it fills (`MainEngines` → `thrusters`).

***

### kind

> `readonly` **kind**: [`SlotKind`](../wiki/ships.TypeAlias.SlotKind)

Defined in: [src/ships/slots.ts:350](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/slots.ts#L350)

Which kind of mount the key names.

***

### restriction?

> `readonly` `optional` **restriction?**: [`SlotRestriction`](../wiki/ships.TypeAlias.SlotRestriction)

Defined in: [src/ships/slots.ts:369](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/slots.ts#L369)

The restriction the key implies (`Military01` → `military`,
`LargeMiningHardpoint1` → `mining`). Frontier gives every restricted mount its
own journal name, so a key alone is enough to tell.

***

### size

> `readonly` **size**: `number` \| `null`

Defined in: [src/ships/slots.ts:363](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/slots.ts#L363)

Slot size (class), 1–8, or `null` when the key does not encode one and the mount
has one to encode (`Radar`, `Military01`, `Cargo01`, …) — the hull's layout
carries the size instead.

#### Remarks

`null` is not the only "no size here" answer. A mount whose fit rules are not
size-based reads `0` rather than `null` — `TinyHardpoint1` and `Armour` both do,
matching the `size` on a [BuildSlot](../wiki/ships.TypeAlias.BuildSlot) — and `CargoHatch` reads `1`. So test
`parsed.size` for falsiness, or against the [ParsedSlot.kind](#kind) you expect;
`=== null` alone treats a utility mount as a sized slot.
