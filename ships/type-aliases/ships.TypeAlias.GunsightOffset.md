[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / GunsightOffset

# Type Alias: GunsightOffset

> **GunsightOffset** = readonly \[`number`, `number`\]

Defined in: [src/ships/gunsights.ts:27](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/gunsights.ts#L27)

One fixed weapon's camera-relative origin in metres.

## Remarks

The first value is horizontal: positive points right. The second is vertical:
positive points up. Divide each value by a positive target range in metres to obtain
the corresponding angular tangent; [projectGunsight](../wiki/ships.Function.projectGunsight) performs that operation.
