[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / LoadoutIssue

# Interface: LoadoutIssue

Defined in: [src/ships/loadout-validation.ts:85](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/loadout-validation.ts#L85)

One validation diagnostic.

## Properties

### code

> `readonly` **code**: [`LoadoutIssueCode`](../wiki/ships.TypeAlias.LoadoutIssueCode)

Defined in: [src/ships/loadout-validation.ts:87](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/loadout-validation.ts#L87)

Machine-readable reason.

***

### message

> `readonly` **message**: `string`

Defined in: [src/ships/loadout-validation.ts:102](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/loadout-validation.ts#L102)

Human-readable explanation.

***

### params?

> `readonly` `optional` **params?**: `Readonly`\<`Record`\<`string`, [`LoadoutIssueParam`](../wiki/ships.TypeAlias.LoadoutIssueParam)\>\>

Defined in: [src/ships/loadout-validation.ts:104](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/loadout-validation.ts#L104)

Values interpolated into `message`, for consumers composing localized text.

***

### severity

> `readonly` **severity**: `"error"` \| `"incomplete"`

Defined in: [src/ships/loadout-validation.ts:96](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/loadout-validation.ts#L96)

Invalid input is an error; a missing required module makes the build incomplete.

#### Remarks

Only `error` clears [LoadoutValidation.valid](../wiki/ships.Interface.LoadoutValidation#valid). Either severity clears
[LoadoutValidation.complete](../wiki/ships.Interface.LoadoutValidation#complete). Branch on [code](#code) rather than on this:
one severity covers findings that belong in different places on a panel.

***

### slot?

> `readonly` `optional` **slot?**: `string`

Defined in: [src/ships/loadout-validation.ts:98](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/loadout-validation.ts#L98)

Slot involved, in the build's own spelling when possible.

***

### symbol?

> `readonly` `optional` **symbol?**: `string`

Defined in: [src/ships/loadout-validation.ts:100](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/loadout-validation.ts#L100)

Module symbol involved, when any.
