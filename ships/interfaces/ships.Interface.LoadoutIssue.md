[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / LoadoutIssue

# Interface: LoadoutIssue

Defined in: [src/ships/loadout-validation.ts:84](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9bcf8bc40d02fb992133fecd9a9d4bcb80968470/typescript/src/ships/loadout-validation.ts#L84)

One validation diagnostic.

## Properties

### code

> `readonly` **code**: [`LoadoutIssueCode`](../wiki/ships.TypeAlias.LoadoutIssueCode)

Defined in: [src/ships/loadout-validation.ts:86](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9bcf8bc40d02fb992133fecd9a9d4bcb80968470/typescript/src/ships/loadout-validation.ts#L86)

Machine-readable reason.

***

### message

> `readonly` **message**: `string`

Defined in: [src/ships/loadout-validation.ts:104](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9bcf8bc40d02fb992133fecd9a9d4bcb80968470/typescript/src/ships/loadout-validation.ts#L104)

Human-readable explanation.

***

### params?

> `readonly` `optional` **params?**: `Readonly`\<`Record`\<`string`, [`LoadoutIssueParam`](../wiki/ships.TypeAlias.LoadoutIssueParam)\>\>

Defined in: [src/ships/loadout-validation.ts:106](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9bcf8bc40d02fb992133fecd9a9d4bcb80968470/typescript/src/ships/loadout-validation.ts#L106)

Values interpolated into `message`, for consumers composing localized text.

***

### severity

> `readonly` **severity**: `"warning"` \| `"error"` \| `"incomplete"`

Defined in: [src/ships/loadout-validation.ts:98](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9bcf8bc40d02fb992133fecd9a9d4bcb80968470/typescript/src/ships/loadout-validation.ts#L98)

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

Defined in: [src/ships/loadout-validation.ts:100](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9bcf8bc40d02fb992133fecd9a9d4bcb80968470/typescript/src/ships/loadout-validation.ts#L100)

Slot involved, in the build's own spelling when possible.

***

### symbol?

> `readonly` `optional` **symbol?**: `string`

Defined in: [src/ships/loadout-validation.ts:102](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9bcf8bc40d02fb992133fecd9a9d4bcb80968470/typescript/src/ships/loadout-validation.ts#L102)

Module symbol involved, when any.
