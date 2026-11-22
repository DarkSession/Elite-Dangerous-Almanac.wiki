[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / SlefHeader

# Interface: SlefHeader

Defined in: [src/ships/slef.ts:37](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/slef.ts#L37)

The envelope header — which app produced the export.

## Properties

### appCustomProperties?

> `readonly` `optional` **appCustomProperties?**: `Readonly`\<`Record`\<`string`, `unknown`\>\>

Defined in: [src/ships/slef.ts:48](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/slef.ts#L48)

App-specific extra fields, when given.

***

### appName

> `readonly` **appName**: `string`

Defined in: [src/ships/slef.ts:39](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/slef.ts#L39)

Exporting app's name, e.g. `"EDSY"`.

***

### appURL?

> `readonly` `optional` **appURL?**: `string`

Defined in: [src/ships/slef.ts:46](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/slef.ts#L46)

A link back to the build in the exporting app, when given.

***

### appVersion

> `readonly` **appVersion**: `string` \| `number`

Defined in: [src/ships/slef.ts:44](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/slef.ts#L44)

Exporting app's version. The spec calls for a string; some apps emit a
number, so both are accepted.
