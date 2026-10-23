[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / materialsInCategory

# Function: materialsInCategory()

> **materialsInCategory**(`category`): [`Material`](../wiki/materials.Interface.Material)[]

Defined in: [src/materials/materials.ts:358](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/materials/materials.ts#L358)

Every material in a given category, in catalogue order.

## Parameters

### category

`string`

The category to match: `'raw'`, `'manufactured'` or `'encoded'`.
Leading/trailing whitespace and case are ignored, like every other lookup here.

## Returns

[`Material`](../wiki/materials.Interface.Material)[]

A new array of matches (possibly empty).

## Remarks

The same answer as importing that category's own catalogue module, reached from a
string — which is what you have when the category came from a dropdown or a saved
filter rather than from your own source code.

## Throws

If `category` is present and not a string. A nullish
`category` is a miss, answered the way an unrecognised one is.

## Example

```ts
import { materialsInCategory } from '@elite-dangerous-almanac/core/materials/materials';

materialsInCategory('encoded')[0]?.name;         // -> 'Anomalous Bulk Scan Data'
materialsInCategory('Encoded')[0]?.name;         // -> 'Anomalous Bulk Scan Data'; case is ignored
```
