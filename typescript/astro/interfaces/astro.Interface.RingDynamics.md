[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / RingDynamics

# Interface: RingDynamics

Defined in: [src/astro/body-rings.ts:71](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/typescript/src/astro/body-rings.ts#L71)

How fast a ring turns, and how fast each of its edges is therefore moving.

## Properties

### innerVelocity

> `readonly` **innerVelocity**: `number`

Defined in: [src/astro/body-rings.ts:77](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/typescript/src/astro/body-rings.ts#L77)

Speed of the inner edge, in m/s. The slower one, because the ring turns rigidly.

***

### nominalRadius

> `readonly` **nominalRadius**: `number`

Defined in: [src/astro/body-rings.ts:75](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/typescript/src/astro/body-rings.ts#L75)

The radius that period is taken at, in metres — see [ringDynamics](../wiki/astro.Function.ringDynamics).

***

### orbitalPeriod

> `readonly` **orbitalPeriod**: `number`

Defined in: [src/astro/body-rings.ts:73](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/typescript/src/astro/body-rings.ts#L73)

The single period the whole ring turns in, in seconds.

***

### outerVelocity

> `readonly` **outerVelocity**: `number`

Defined in: [src/astro/body-rings.ts:79](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/typescript/src/astro/body-rings.ts#L79)

Speed of the outer edge, in m/s.
