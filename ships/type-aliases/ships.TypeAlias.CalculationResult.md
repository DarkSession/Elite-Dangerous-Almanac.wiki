[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / CalculationResult

# Type Alias: CalculationResult\<T\>

> **CalculationResult**\<`T`\> = \{ `complete`: `true`; `issues`: readonly \[\]; `value`: `T`; \} \| \{ `complete`: `false`; `issues`: readonly \[[`CalculationIssue`](../wiki/ships.Interface.CalculationIssue), `...CalculationIssue[]`\]; `value`: `null`; \}

Defined in: [src/ships/loadout-calculations.ts:53](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/a23c4d4c7ad5888f73e07352036d2acb8948a75e/typescript/src/ships/loadout-calculations.ts#L53)

A metric and the evidence for whether it is complete.

## Type Parameters

### T

`T`

The calculated value.

## Union Members

### Type Literal

\{ `complete`: `true`; `issues`: readonly \[\]; `value`: `T`; \}

#### complete

> `readonly` **complete**: `true`

Discriminator for a complete calculation.

#### issues

> `readonly` **issues**: readonly \[\]

Complete calculations have no blocking issues.

#### value

> `readonly` **value**: `T`

The complete calculated value.

***

### Type Literal

\{ `complete`: `false`; `issues`: readonly \[[`CalculationIssue`](../wiki/ships.Interface.CalculationIssue), `...CalculationIssue[]`\]; `value`: `null`; \}

#### complete

> `readonly` **complete**: `false`

Discriminator for an incomplete calculation.

#### issues

> `readonly` **issues**: readonly \[[`CalculationIssue`](../wiki/ships.Interface.CalculationIssue), `...CalculationIssue[]`\]

One or more missing or unavailable dependencies.

#### value

> `readonly` **value**: `null`

Unavailable calculations never expose a misleading partial value.
