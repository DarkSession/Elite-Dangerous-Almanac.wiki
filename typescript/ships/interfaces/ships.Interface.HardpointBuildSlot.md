[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / HardpointBuildSlot

# Interface: HardpointBuildSlot

Defined in: [src/ships/slots.ts:214](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/slots.ts#L214)

A weapon hardpoint, optionally restricted to a weapon family.

## Extends

- [`BuildSlotBase`](../wiki/ships.Interface.BuildSlotBase)

## Properties

### alsoTakes?

> `readonly` `optional` **alsoTakes?**: `"mining"`

Defined in: [src/ships/slots.ts:223](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/slots.ts#L223)

A restriction whose reserved modules this unrestricted hardpoint takes in addition
to every weapon. See [HardpointSlotSpec.alsoTakes](../wiki/ships.Interface.HardpointSlotSpec#alsotakes).

***

### core?

> `readonly` `optional` **core?**: `undefined`

Defined in: [src/ships/slots.ts:225](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/slots.ts#L225)

Hardpoints never name a core module function.

***

### key

> `readonly` **key**: `string`

Defined in: [src/ships/slots.ts:192](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/slots.ts#L192)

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

> `readonly` **kind**: `"hardpoint"`

Defined in: [src/ships/slots.ts:216](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/slots.ts#L216)

Discriminator for a weapon hardpoint.

***

### restriction?

> `readonly` `optional` **restriction?**: `"mining"`

Defined in: [src/ships/slots.ts:218](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/slots.ts#L218)

The weapon family this hardpoint requires, when restricted.

***

### size

> `readonly` **size**: `number`

Defined in: [src/ships/slots.ts:198](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/slots.ts#L198)

Slot size (class). Core/optional/hardpoint slots are 1–8; utility and armour
use `0` placeholders because their fit rules are not size-based, while the
fixed cargo hatch uses `1`.

#### Inherited from

[`BuildSlotBase`](../wiki/ships.Interface.BuildSlotBase).[`size`](../wiki/ships.Interface.BuildSlotBase#size)
