[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / shieldRecovery

# Function: shieldRecovery()

> **shieldRecovery**(`input`): [`ShieldRecovery`](../wiki/ships.Interface.ShieldRecovery)

Defined in: [src/ships/shield-recovery.ts:144](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/shield-recovery.ts#L144)

Calculate shield recovery and regeneration times at one SYS-pip allocation.

## Parameters

### input

[`ShieldRecoveryInput`](../wiki/ships.Interface.ShieldRecoveryInput)

Shield strength, generator rates and power-distributor figures.

## Returns

[`ShieldRecovery`](../wiki/ships.Interface.ShieldRecovery)

Rates and seconds to 50%/100%. A phase that cannot finish returns `Infinity`.

## Throws

If `systemsPips` is outside `[0, 4]`, or any numeric input is
negative or not finite.

## Example

```ts
import { shieldRecovery } from '@elite-dangerous-almanac/core/ships/shield-recovery';

shieldRecovery({
  strength: 200, regenRate: 2, brokenRegenRate: 4,
  distributorDraw: 0.6, systemsCapacity: 20, systemsRecharge: 2,
}).recoveryTime; // -> 41
```
