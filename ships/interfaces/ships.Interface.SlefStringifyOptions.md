[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / SlefStringifyOptions

# Interface: SlefStringifyOptions

Defined in: [src/ships/slef.ts:584](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/slef.ts#L584)

Options for [stringifySlef](../wiki/ships.Function.stringifySlef).

## Properties

### indent?

> `readonly` `optional` **indent?**: `number`

Defined in: [src/ships/slef.ts:589](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/slef.ts#L589)

Spaces per indent level. `0` — the default — emits compact JSON, which is what
the clipboard-and-paste exchange these exports travel by wants.
