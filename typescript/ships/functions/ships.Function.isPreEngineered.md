[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / isPreEngineered

# Function: isPreEngineered()

> **isPreEngineered**(`symbol`): `boolean`

Defined in: [src/ships/pre-engineered.ts:222](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f8688953701cab881780a8e9b82a34e98ec98fd/typescript/src/ships/pre-engineered.ts#L222)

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
