[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / classifyEccentricity

# Function: classifyEccentricity()

> **classifyEccentricity**(`eccentricity`): [`EccentricityClass`](../wiki/astro.TypeAlias.EccentricityClass)

Defined in: [src/astro/body-orbit.ts:131](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/astro/body-orbit.ts#L131)

Which of the four descriptive bands an eccentricity falls in.

## Parameters

### eccentricity

`number`

An orbital eccentricity, as
[Eccentricity](../wiki/astro.Interface.BodyProperties#eccentricity) carries it: `0` for a circle, rising
towards `1` for a long ellipse.

## Returns

[`EccentricityClass`](../wiki/astro.TypeAlias.EccentricityClass)

The band. See [EccentricityClass](../wiki/astro.TypeAlias.EccentricityClass) for the thresholds.

## Throws

If `eccentricity` is not a finite non-negative number. This takes a
bare number rather than a body, so there is no absent field for a bad one to be.

## Example

```ts
import { classifyEccentricity } from '@elite-dangerous-almanac/core/astro/body-orbit';

classifyEccentricity(0); // -> 'circular'
classifyEccentricity(0.0549); // -> 'nearly-circular'
classifyEccentricity(0.9); // -> 'highly-eccentric'
```
