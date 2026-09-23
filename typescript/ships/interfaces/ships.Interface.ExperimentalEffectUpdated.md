[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ExperimentalEffectUpdated

# Interface: ExperimentalEffectUpdated

Defined in: [src/ships/ship-loadout.ts:297](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/ships/ship-loadout.ts#L297)

Successful effect-only engineering edit.

## Properties

### experimentalEffectSymbol

> `readonly` **experimentalEffectSymbol**: `string` \| `null`

Defined in: [src/ships/ship-loadout.ts:303](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/ships/ship-loadout.ts#L303)

Effect symbol after the edit, or `null` when it was removed.

***

### kind

> `readonly` **kind**: `"updated"`

Defined in: [src/ships/ship-loadout.ts:299](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/ships/ship-loadout.ts#L299)

Discriminator for an edit that changed the fitted module.

***

### previousExperimentalEffectSymbol

> `readonly` **previousExperimentalEffectSymbol**: `string` \| `null`

Defined in: [src/ships/ship-loadout.ts:301](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/ships/ship-loadout.ts#L301)

Effect symbol before the edit, or `null` when none was present.
