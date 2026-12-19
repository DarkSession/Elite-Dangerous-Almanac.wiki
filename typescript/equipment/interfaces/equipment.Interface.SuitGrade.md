[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / SuitGrade

# Interface: SuitGrade

Defined in: [src/equipment/suits.ts:71](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/equipment/suits.ts#L71)

The stats of one suit at one equipment grade.

## Remarks

A suit defends in two layers, and each layer has its own four resistances. The four
here are the armour's: they apply to the [Suit.health](../wiki/equipment.Interface.Suit#health) pool, and the Damage
Resistance modification moves them. The shield's four sit on [Suit](../wiki/equipment.Interface.Suit), because a
grade leaves them alone.

## Example

```ts
import { getSuitByFamily, getSuitGrade } from '@elite-dangerous-almanac/core/equipment/suits';

const suit = getSuitByFamily('tacticalsuit')!;
// The shield is weak against a laser; the armour behind it is strong.
suit.shieldThermalResistance; // -> -0.5
getSuitGrade(suit, 5)!.armourThermalResistance; // -> 0.8
```

## Properties

### armourExplosiveResistance

> `readonly` **armourExplosiveResistance**: `number`

Defined in: [src/equipment/suits.ts:87](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/equipment/suits.ts#L87)

Armour explosive damage resistance as a fraction.

***

### armourKineticResistance

> `readonly` **armourKineticResistance**: `number`

Defined in: [src/equipment/suits.ts:81](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/equipment/suits.ts#L81)

Armour kinetic damage resistance as a fraction; negative values increase damage.

***

### armourPlasmaResistance

> `readonly` **armourPlasmaResistance**: `number`

Defined in: [src/equipment/suits.ts:85](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/equipment/suits.ts#L85)

Armour plasma damage resistance as a fraction; negative values increase damage.

***

### armourThermalResistance

> `readonly` **armourThermalResistance**: `number`

Defined in: [src/equipment/suits.ts:83](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/equipment/suits.ts#L83)

Armour thermal damage resistance as a fraction.

***

### modificationSlots

> `readonly` **modificationSlots**: `number`

Defined in: [src/equipment/suits.ts:75](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/equipment/suits.ts#L75)

Permanent engineering-modification slots available, from `0` through `4`.

***

### shieldRegeneration

> `readonly` **shieldRegeneration**: `number`

Defined in: [src/equipment/suits.ts:79](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/equipment/suits.ts#L79)

Shield points regenerated per second.

***

### shieldStrength

> `readonly` **shieldStrength**: `number`

Defined in: [src/equipment/suits.ts:77](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/equipment/suits.ts#L77)

Base shield strength in shield points.

***

### symbol

> `readonly` **symbol**: `string`

Defined in: [src/equipment/suits.ts:73](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/equipment/suits.ts#L73)

Frontier item symbol for this exact suit and grade.
