[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / CalculationIssueReason

# Type Alias: CalculationIssueReason

> **CalculationIssueReason** = `"missing"` \| `"unresolved"` \| `"disabled"` \| `"shed"` \| `"invalid"`

Defined in: [src/ships/loadout-calculations.ts:21](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/ships/loadout-calculations.ts#L21)

Stable reason a build metric could not produce a value.

`missing` means the shield generator is not fitted; `unresolved` means a fitted module
or numeric dependency is absent from the supplied data; `disabled` is the module switch;
`shed` is the priority budget; and `invalid` identifies a non-physical known value.
