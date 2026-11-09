[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / SimpleBuildSlot

# Interface: SimpleBuildSlot

Defined in: [src/ships/slots.ts:241](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/slots.ts#L241)

A utility, armour, or cargo-hatch mount with no kind-specific fields.

## Extends

- [`BuildSlotBase`](../wiki/ships.Interface.BuildSlotBase)

## Properties

### alsoTakes?

> `readonly` `optional` **alsoTakes?**: `undefined`

Defined in: [src/ships/slots.ts:247](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/slots.ts#L247)

Only a hardpoint takes a reserved module beside its own kind.

***

### core?

> `readonly` `optional` **core?**: `undefined`

Defined in: [src/ships/slots.ts:249](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/slots.ts#L249)

These mounts never name a core module function.

***

### key

> `readonly` **key**: `string`

Defined in: [src/ships/slots.ts:192](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/slots.ts#L192)

Stable, journal-compatible slot key, e.g. `"PowerPlant"`, `"HugeHardpoint1"`,
`"TinyHardpoint2"`, `"Slot01_Size6"`, `"Military01"`,
`"PlanetaryApproachSuite"`, and on a restricted mount
`"LargeMiningHardpoint1"`, `"Cargo01"`, `"LimpetController01"`,
`"FighterBay01"`, `"Passenger01"`.

#### Remarks

This is the string every `slotKey` argument takes. It is matched
**case-insensitively** and otherwise exactly — no surrounding whitespace, no
abbreviation — because a SLEF producer may lower-case the game's own identifier,
as the specification's own example does. Enumerate keys with
`ShipLoadout.slots()` rather than typing them. Note a core [BuildSlot](../wiki/ships.TypeAlias.BuildSlot)'s
`core` function name is a *different* string (`thrusters` vs the key
`MainEngines`); see [CoreSlotType](../wiki/ships.TypeAlias.CoreSlotType).

**Do not compute one.** The numbering looks regular and on some hulls is
not: the Anaconda's smallest optionals are `Slot13_Size2` and `Slot14_Size1`
with no slots 11 or 12, the Type-9 Heavy starts at `Slot00_Size8`, the Type-7
Transporter uses the number `09` twice, and the Keelback's `Slot03_Size3` sits
on a size-**4** mount. Such a mount carries its own `name`; see
[enumerateSlots](../wiki/ships.Function.enumerateSlots).

#### Inherited from

[`BuildSlotBase`](../wiki/ships.Interface.BuildSlotBase).[`key`](../wiki/ships.Interface.BuildSlotBase#key)

***

### kind

> `readonly` **kind**: `"utility"` \| `"armour"` \| `"cargoHatch"`

Defined in: [src/ships/slots.ts:243](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/slots.ts#L243)

The exact simple mount kind.

***

### restriction?

> `readonly` `optional` **restriction?**: `undefined`

Defined in: [src/ships/slots.ts:245](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/slots.ts#L245)

These mounts are never family-restricted.

***

### size

> `readonly` **size**: `number`

Defined in: [src/ships/slots.ts:198](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/slots.ts#L198)

Slot size (class). Core/optional/hardpoint slots are 1–8; utility and armour
use `0` placeholders because their fit rules are not size-based, while the
fixed cargo hatch uses `1`.

#### Inherited from

[`BuildSlotBase`](../wiki/ships.Interface.BuildSlotBase).[`size`](../wiki/ships.Interface.BuildSlotBase#size)
