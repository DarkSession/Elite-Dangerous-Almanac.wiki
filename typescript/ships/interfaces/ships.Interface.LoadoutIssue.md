[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / LoadoutIssue

# Interface: LoadoutIssue

Defined in: [src/ships/loadout-validation.ts:85](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/loadout-validation.ts#L85)

One validation diagnostic.

## Properties

### code

> `readonly` **code**: [`LoadoutIssueCode`](../wiki/ships.TypeAlias.LoadoutIssueCode)

Defined in: [src/ships/loadout-validation.ts:87](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/loadout-validation.ts#L87)

Machine-readable reason.

***

### message

> `readonly` **message**: `string`

Defined in: [src/ships/loadout-validation.ts:105](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/loadout-validation.ts#L105)

Human-readable explanation.

***

### params?

> `readonly` `optional` **params?**: `Readonly`\<`Record`\<`string`, [`LoadoutIssueParam`](../wiki/ships.TypeAlias.LoadoutIssueParam)\>\>

Defined in: [src/ships/loadout-validation.ts:107](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/loadout-validation.ts#L107)

Values interpolated into `message`, for consumers composing localized text.

***

### severity

> `readonly` **severity**: `"warning"` \| `"error"` \| `"incomplete"`

Defined in: [src/ships/loadout-validation.ts:99](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/loadout-validation.ts#L99)

Invalid input is an error; a missing required module makes the build incomplete;
a warning is a build that flies, but not at every load it can carry.

#### Remarks

Only `error` clears [LoadoutValidation.valid](../wiki/ships.Interface.LoadoutValidation#valid), and only `error` or
`incomplete` clears [LoadoutValidation.complete](../wiki/ships.Interface.LoadoutValidation#complete). A `warning` is a note
against a legal, fully-mounted build, so it leaves both answers alone. Branch on
[code](#code) rather than on this: one severity covers findings that belong in
different places on a panel.

***

### slot?

> `readonly` `optional` **slot?**: `string`

Defined in: [src/ships/loadout-validation.ts:101](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/loadout-validation.ts#L101)

Slot involved, in the build's own spelling when possible.

***

### symbol?

> `readonly` `optional` **symbol?**: `string`

Defined in: [src/ships/loadout-validation.ts:103](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/loadout-validation.ts#L103)

Module symbol involved, when any.
