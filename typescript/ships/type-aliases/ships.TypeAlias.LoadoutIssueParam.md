[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / LoadoutIssueParam

# Type Alias: LoadoutIssueParam

> **LoadoutIssueParam** = `string` \| `number` \| readonly `string`[]

Defined in: [src/ships/loadout-validation.ts:79](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/loadout-validation.ts#L79)

One language-neutral value carried by a structured loadout diagnostic: a scalar
string/number, or a string list the consumer can format for its locale. Paired name
and symbol lists use the same order so display names align with stable identifiers.
