[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ModuleReinforcementParams

# Interface: ModuleReinforcementParams

Defined in: [src/ships/armour.ts:74](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/ships/armour.ts#L74)

One fitted module reinforcement package.

## Properties

### integrity?

> `readonly` `optional` **integrity?**: `number`

Defined in: [src/ships/armour.ts:78](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/ships/armour.ts#L78)

The package's own integrity, which soaks module damage. Defaults to `0`.

***

### moduleProtection?

> `readonly` `optional` **moduleProtection?**: `number`

Defined in: [src/ships/armour.ts:76](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/ships/armour.ts#L76)

The fraction of module damage the package absorbs (`0.3` = 30%). Defaults to `0`.
