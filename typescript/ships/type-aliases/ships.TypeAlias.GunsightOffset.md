[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / GunsightOffset

# Type Alias: GunsightOffset

> **GunsightOffset** = readonly \[`horizontalOffsetMetres`: `number`, `verticalOffsetMetres`: `number`\]

Defined in: [src/ships/gunsights.ts:27](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/ships/gunsights.ts#L27)

One fixed weapon's camera-relative origin in metres.

## Remarks

The first value is horizontal: positive points right. The second is vertical:
positive points up. Divide each value by a positive target range in metres to obtain
the corresponding angular tangent; [projectGunsight](../wiki/ships.Function.projectGunsight) performs that operation.
