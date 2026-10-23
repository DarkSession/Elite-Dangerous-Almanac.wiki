[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / isPreEngineered

# Function: isPreEngineered()

> **isPreEngineered**(`symbol`): `boolean`

Defined in: [src/ships/pre-engineered.ts:218](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/ships/pre-engineered.ts#L218)

Whether a module has at least one known pre-engineered form.

## Parameters

### symbol

`string`

A module symbol. Leading/trailing whitespace and case are ignored.

## Returns

`boolean`

`true` when [getPreEngineeredVariants](../wiki/ships.Function.getPreEngineeredVariants) would return anything.

## Throws

If `symbol` is present and not a string. A nullish
`symbol` is a miss, answered the way an unrecognised one is.

## Example

```ts
import { isPreEngineered } from '@elite-dangerous-almanac/core/ships/pre-engineered';

isPreEngineered('Hpt_Railgun_Fixed_Medium'); // -> true
isPreEngineered('Int_Hyperdrive_Size2_Class1'); // -> false
```
