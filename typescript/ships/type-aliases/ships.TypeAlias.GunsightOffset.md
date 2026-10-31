[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / GunsightOffset

# Type Alias: GunsightOffset

> **GunsightOffset** = readonly \[`horizontalOffsetMetres`: `number`, `verticalOffsetMetres`: `number`\]

Defined in: [src/ships/gunsights.ts:27](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/gunsights.ts#L27)

One fixed weapon's camera-relative origin in metres.

## Remarks

The first value is horizontal: positive points right. The second is vertical:
positive points up. Divide each value by a positive target range in metres to obtain
the corresponding angular tangent; [projectGunsight](../wiki/ships.Function.projectGunsight) performs that operation.
