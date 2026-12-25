[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ParsedSlot

# Interface: ParsedSlot

Defined in: [src/ships/slots.ts:380](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L380)

What a journal slot key says about the mount, as [parseSlotName](../wiki/ships.Function.parseSlotName) reads it.

## Properties

### core?

> `readonly` `optional` **core?**: [`CoreSlotType`](../wiki/ships.TypeAlias.CoreSlotType)

Defined in: [src/ships/slots.ts:403](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L403)

For a core key, the core function it fills (`MainEngines` → `thrusters`).

***

### kind

> `readonly` **kind**: [`SlotKind`](../wiki/ships.TypeAlias.SlotKind)

Defined in: [src/ships/slots.ts:382](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L382)

Which kind of mount the key names.

***

### restriction?

> `readonly` `optional` **restriction?**: [`SlotRestriction`](../wiki/ships.TypeAlias.SlotRestriction)

Defined in: [src/ships/slots.ts:401](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L401)

The restriction the key implies (`Military01` → `military`,
`LargeMiningHardpoint1` → `mining`). Frontier gives every restricted mount its
own journal name, so a key alone is enough to tell.

***

### size

> `readonly` **size**: `number` \| `null`

Defined in: [src/ships/slots.ts:395](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L395)

Slot size (class), 1–8, or `null` when the key does not encode one and the mount
has one to encode (`Radar`, `Military01`, `Cargo01`, …) — the hull's layout
carries the size instead.

#### Remarks

`null` is not the only "no size here" answer. A mount whose fit rules are not
size-based reads `0` rather than `null` — `TinyHardpoint1` and `Armour` both do,
matching the `size` on a [BuildSlot](../wiki/ships.TypeAlias.BuildSlot) — and `CargoHatch` reads `1`. So test
`parsed.size` for falsiness, or against the [ParsedSlot.kind](#kind) you expect;
`=== null` alone treats a utility mount as a sized slot.
