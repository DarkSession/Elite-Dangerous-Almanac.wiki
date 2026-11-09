[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / CalculationIssueReason

# Type Alias: CalculationIssueReason

> **CalculationIssueReason** = `"missing"` \| `"unresolved"` \| `"disabled"` \| `"shed"` \| `"invalid"`

Defined in: [src/ships/loadout-calculations.ts:21](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/ships/loadout-calculations.ts#L21)

Stable reason a build metric could not produce a value.

`missing` means the shield generator is not fitted; `unresolved` means a fitted module
or numeric dependency is absent from the supplied data; `disabled` is the module switch;
`shed` is the priority budget; and `invalid` identifies a non-physical known value.
