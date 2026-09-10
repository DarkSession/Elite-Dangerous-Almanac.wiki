[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / CalculationIssueReason

# Type Alias: CalculationIssueReason

> **CalculationIssueReason** = `"missing"` \| `"unresolved"` \| `"disabled"` \| `"shed"` \| `"invalid"`

Defined in: [src/ships/loadout-calculations.ts:21](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6c0cf030c1a2d20b6473b99ebdfb44b383e8613d/typescript/src/ships/loadout-calculations.ts#L21)

Stable reason a build metric could not produce a value.

`missing` means the shield generator is not fitted; `unresolved` means a fitted module
or numeric dependency is absent from the supplied data; `disabled` is the module switch;
`shed` is the priority budget; and `invalid` identifies a non-physical known value.
