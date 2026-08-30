[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / LoadoutIssueParam

# Type Alias: LoadoutIssueParam

> **LoadoutIssueParam** = `string` \| `number` \| readonly `string`[]

Defined in: [src/ships/loadout-validation.ts:72](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/ships/loadout-validation.ts#L72)

One language-neutral value carried by a structured loadout diagnostic: a scalar
string/number, or a string list the consumer can format for its locale. Paired name
and symbol lists use the same order so display names align with stable identifiers.
