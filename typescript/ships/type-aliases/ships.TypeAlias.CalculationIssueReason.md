[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / CalculationIssueReason

# Type Alias: CalculationIssueReason

> **CalculationIssueReason** = `"missing"` \| `"unresolved"` \| `"disabled"` \| `"shed"` \| `"invalid"`

Defined in: [src/ships/loadout-calculations.ts:21](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/loadout-calculations.ts#L21)

Stable reason a build metric could not produce a value.

`missing` means the shield generator is not fitted; `unresolved` means a fitted module
or numeric dependency is absent from the supplied data; `disabled` is the module switch;
`shed` is the priority budget; and `invalid` identifies a non-physical known value.
