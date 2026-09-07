[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / GunsightOffset

# Type Alias: GunsightOffset

> **GunsightOffset** = readonly \[`number`, `number`\]

Defined in: [src/ships/gunsights.ts:27](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/ships/gunsights.ts#L27)

One fixed weapon's camera-relative origin in metres.

## Remarks

The first value is horizontal: positive points right. The second is vertical:
positive points up. Divide each value by a positive target range in metres to obtain
the corresponding angular tangent; [projectGunsight](../wiki/ships.Function.projectGunsight) performs that operation.
