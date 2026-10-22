[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / PermitLockedSystem

# Interface: PermitLockedSystem

Defined in: [src/astro/permit-locked-systems.ts:17](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/astro/permit-locked-systems.ts#L17)

One individually permit-locked system.

## Properties

### id64

> `readonly` **id64**: `bigint`

Defined in: [src/astro/permit-locked-systems.ts:29](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/astro/permit-locked-systems.ts#L29)

The system's 64-bit system address, as reported by the player journal's
`SystemAddress` field.

#### Remarks

Most of these systems are hand-named rather than procedural, so their address
cannot be computed from the name. It is recorded from Spansh/EDSM; see
[`data/astro/SOURCES.md`](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/main/data/astro/SOURCES.md).

***

### name

> `readonly` **name**: `string`

Defined in: [src/astro/permit-locked-systems.ts:19](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/astro/permit-locked-systems.ts#L19)

Canonically-cased system name, e.g. `"Shinrarta Dezhra"`.
