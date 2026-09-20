[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ValidationModule

# Interface: ValidationModule

Defined in: [src/ships/loadout-validation.ts:121](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/loadout-validation.ts#L121)

One fitted module reduced to what structural validation needs.

## Properties

### exclusionGroup?

> `readonly` `optional` **exclusionGroup?**: [`ModuleExclusionGroup`](../wiki/ships.TypeAlias.ModuleExclusionGroup)

Defined in: [src/ships/loadout-validation.ts:138](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/loadout-validation.ts#L138)

One-per-ship family, when the resolved module belongs to one.

***

### fitConstraint?

> `readonly` `optional` **fitConstraint?**: [`ModuleFitConstraint`](../wiki/ships.TypeAlias.ModuleFitConstraint)

Defined in: [src/ships/loadout-validation.ts:131](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/loadout-validation.ts#L131)

Stable reason for `fitError`, when supplied by the fitting implementation.

***

### fitError

> `readonly` **fitError**: `string` \| `null`

Defined in: [src/ships/loadout-validation.ts:129](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/loadout-validation.ts#L129)

Why the resolved module does not fit, or `null` when it fits.

***

### fitParams?

> `readonly` `optional` **fitParams?**: `Readonly`\<`Record`\<`string`, [`LoadoutIssueParam`](../wiki/ships.TypeAlias.LoadoutIssueParam)\>\>

Defined in: [src/ships/loadout-validation.ts:136](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/loadout-validation.ts#L136)

Dynamic values used by the fitting explanation. `slot`, `symbol` and
`constraint` are reserved: validation always supplies their canonical values.

***

### limitGroup?

> `readonly` `optional` **limitGroup?**: `"experimentalWeapon"`

Defined in: [src/ships/loadout-validation.ts:140](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/loadout-validation.ts#L140)

Per-ship count family this resolved module consumes, when any.

***

### limitIncrease?

> `readonly` `optional` **limitIncrease?**: [`ModuleLimitIncrease`](../wiki/ships.Interface.ModuleLimitIncrease)

Defined in: [src/ships/loadout-validation.ts:142](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/loadout-validation.ts#L142)

Per-ship count allowance increase this resolved module grants, when any.

***

### requiresKnownSlot?

> `readonly` `optional` **requiresKnownSlot?**: `boolean`

Defined in: [src/ships/loadout-validation.ts:127](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/loadout-validation.ts#L127)

Whether this entry must name one of the hull's outfitting slots.

***

### slot

> `readonly` **slot**: `string`

Defined in: [src/ships/loadout-validation.ts:123](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/loadout-validation.ts#L123)

Slot key in the input's own spelling.

***

### symbol

> `readonly` **symbol**: `string`

Defined in: [src/ships/loadout-validation.ts:125](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/loadout-validation.ts#L125)

Module symbol.

***

### thrusterMaxMass?

> `readonly` `optional` **thrusterMaxMass?**: `number`

Defined in: [src/ships/loadout-validation.ts:154](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/loadout-validation.ts#L154)

The mass this module can still move, in tonnes — a thruster's post-engineering
`maxMass`, and the top of its mass curve.

#### Remarks

Present only on the fitted thrusters, and only where their record carries the
figure. Above it the curve contributes nothing and the ship does not move, which
is what [LoadoutValidationInput.mass](../wiki/ships.Interface.LoadoutValidationInput#mass) is weighed against. Leave it off every
other module: a shield generator's curve has a `maxMass` of its own and is not a
limit on the build's mass.
