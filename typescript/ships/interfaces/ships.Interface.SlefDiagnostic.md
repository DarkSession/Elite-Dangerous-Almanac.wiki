[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / SlefDiagnostic

# Interface: SlefDiagnostic

Defined in: [src/ships/slef.ts:439](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/ships/slef.ts#L439)

One entry rejected by [inspectSlef](../wiki/ships.Function.inspectSlef).

## Properties

### code

> `readonly` **code**: [`SlefDiagnosticCode`](../wiki/ships.TypeAlias.SlefDiagnosticCode)

Defined in: [src/ships/slef.ts:443](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/ships/slef.ts#L443)

Stable machine-readable category.

***

### constraint

> `readonly` **constraint**: [`SlefConstraint`](../wiki/ships.TypeAlias.SlefConstraint)

Defined in: [src/ships/slef.ts:447](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/ships/slef.ts#L447)

Stable field-level constraint, suitable for localized message selection.

***

### index

> `readonly` **index**: `number`

Defined in: [src/ships/slef.ts:441](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/ships/slef.ts#L441)

Zero-based entry index in the top-level array.

***

### message

> `readonly` **message**: `string`

Defined in: [src/ships/slef.ts:449](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/ships/slef.ts#L449)

Human-readable reason the entry was rejected.

***

### params?

> `readonly` `optional` **params?**: `Readonly`\<`Record`\<`string`, `string` \| `number`\>\>

Defined in: [src/ships/slef.ts:451](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/ships/slef.ts#L451)

Values interpolated into `message`, for consumers composing localized text.

***

### path

> `readonly` **path**: `string`

Defined in: [src/ships/slef.ts:445](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/ships/slef.ts#L445)

Property path to the rejected value, including entry and module indexes.
