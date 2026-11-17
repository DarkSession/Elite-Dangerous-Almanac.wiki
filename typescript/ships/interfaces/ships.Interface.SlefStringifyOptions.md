[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / SlefStringifyOptions

# Interface: SlefStringifyOptions

Defined in: [src/ships/slef.ts:584](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/be5678fa767926bbae72af32e534fed4664c8dd4/typescript/src/ships/slef.ts#L584)

Options for [stringifySlef](../wiki/ships.Function.stringifySlef).

## Properties

### indent?

> `readonly` `optional` **indent?**: `number`

Defined in: [src/ships/slef.ts:589](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/be5678fa767926bbae72af32e534fed4664c8dd4/typescript/src/ships/slef.ts#L589)

Spaces per indent level. `0` — the default — emits compact JSON, which is what
the clipboard-and-paste exchange these exports travel by wants.
