[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / CalculationIssueReason

# Type Alias: CalculationIssueReason

> **CalculationIssueReason** = `"missing"` \| `"unresolved"` \| `"disabled"` \| `"shed"` \| `"invalid"`

Defined in: [src/ships/loadout-calculations.ts:21](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/typescript/src/ships/loadout-calculations.ts#L21)

Stable reason a build metric could not produce a value.

`missing` means the shield generator is not fitted; `unresolved` means a fitted module
or numeric dependency is absent from the supplied data; `disabled` is the module switch;
`shed` is the priority budget; and `invalid` identifies a non-physical known value.
