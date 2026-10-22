[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / GunsightOffset

# Type Alias: GunsightOffset

> **GunsightOffset** = readonly \[`number`, `number`\]

Defined in: [src/ships/gunsights.ts:27](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/gunsights.ts#L27)

One fixed weapon's camera-relative origin in metres.

## Remarks

The first value is horizontal: positive points right. The second is vertical:
positive points up. Divide each value by a positive target range in metres to obtain
the corresponding angular tangent; [projectGunsight](../wiki/ships.Function.projectGunsight) performs that operation.
