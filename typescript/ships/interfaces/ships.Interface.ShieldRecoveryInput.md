[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ShieldRecoveryInput

# Interface: ShieldRecoveryInput

Defined in: [src/ships/shield-recovery.ts:15](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/ships/shield-recovery.ts#L15)

Everything [shieldRecovery](../wiki/ships.Function.shieldRecovery) needs about a powered shield and SYS capacitor.

## Properties

### brokenRegenRate

> `readonly` **brokenRegenRate**: `number`

Defined in: [src/ships/shield-recovery.ts:21](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/ships/shield-recovery.ts#L21)

Finite non-negative generator regeneration rate while the shield is broken, in MJ/s.

***

### distributorDraw

> `readonly` **distributorDraw**: `number`

Defined in: [src/ships/shield-recovery.ts:23](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/ships/shield-recovery.ts#L23)

Finite non-negative SYS-capacitor energy spent per 1 MJ regenerated.

***

### regenRate

> `readonly` **regenRate**: `number`

Defined in: [src/ships/shield-recovery.ts:19](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/ships/shield-recovery.ts#L19)

Finite non-negative generator regeneration rate while the shield is raised, in MJ/s.

***

### strength

> `readonly` **strength**: `number`

Defined in: [src/ships/shield-recovery.ts:17](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/ships/shield-recovery.ts#L17)

Finite non-negative total shield strength, including reinforcement, in megajoules.

***

### systemsCapacity

> `readonly` **systemsCapacity**: `number`

Defined in: [src/ships/shield-recovery.ts:25](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/ships/shield-recovery.ts#L25)

Finite non-negative SYS capacity. Zero when no distributor is fitted.

***

### systemsPips?

> `readonly` `optional` **systemsPips?**: `number`

Defined in: [src/ships/shield-recovery.ts:29](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/ships/shield-recovery.ts#L29)

Finite pips assigned to SYS, in `[0, 4]`. Defaults to `4`.

***

### systemsRecharge

> `readonly` **systemsRecharge**: `number`

Defined in: [src/ships/shield-recovery.ts:27](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/ships/shield-recovery.ts#L27)

Finite non-negative maximum SYS recharge rate, per second.
