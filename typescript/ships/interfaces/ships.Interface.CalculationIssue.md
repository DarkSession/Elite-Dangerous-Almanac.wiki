[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / CalculationIssue

# Interface: CalculationIssue

Defined in: [src/ships/loadout-calculations.ts:24](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/ships/loadout-calculations.ts#L24)

An input or fitted-module state that prevented a complete build metric.

## Properties

### field

> `readonly` **field**: `"mass"` \| `"powerDraw"` \| `"powerCapacity"` \| `"heatEfficiency"` \| `"fuelCapacity"` \| `"thrusters"` \| `"frameShiftDrive"` \| `"powerDistributor"` \| `"shieldGenerator"`

Defined in: [src/ships/loadout-calculations.ts:26](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/ships/loadout-calculations.ts#L26)

Calculation input that is missing or unavailable.

***

### message

> `readonly` **message**: `string`

Defined in: [src/ships/loadout-calculations.ts:43](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/ships/loadout-calculations.ts#L43)

Human-readable diagnostic suitable for a log or validation panel.

***

### params?

> `readonly` `optional` **params?**: `Readonly`\<`Record`\<`string`, `string` \| `number`\>\>

Defined in: [src/ships/loadout-calculations.ts:45](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/ships/loadout-calculations.ts#L45)

Values interpolated into `message`, for consumers composing localized text.

***

### reason

> `readonly` **reason**: [`CalculationIssueReason`](../wiki/ships.TypeAlias.CalculationIssueReason)

Defined in: [src/ships/loadout-calculations.ts:37](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/ships/loadout-calculations.ts#L37)

Machine-readable unavailable-state discriminator.

***

### slot?

> `readonly` `optional` **slot?**: `string`

Defined in: [src/ships/loadout-calculations.ts:39](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/ships/loadout-calculations.ts#L39)

Slot containing the incomplete module, when the dependency belongs to a module.

***

### symbol?

> `readonly` `optional` **symbol?**: `string`

Defined in: [src/ships/loadout-calculations.ts:41](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/ships/loadout-calculations.ts#L41)

Module symbol, when the dependency belongs to a module.
