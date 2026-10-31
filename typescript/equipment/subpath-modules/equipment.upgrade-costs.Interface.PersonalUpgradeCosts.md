[@elite-dangerous-almanac/core](../wiki/modules) / [equipment/upgrade-costs](../wiki/equipment.upgrade-costs) / PersonalUpgradeCosts

# Interface: PersonalUpgradeCosts

Defined in: [src/equipment/upgrade-costs.ts:54](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/equipment/upgrade-costs.ts#L54)

The complete personal-equipment grade-upgrade cost catalogue.

## Example

```ts
import {
  PERSONAL_UPGRADE_COSTS,
  type PersonalUpgradeCosts,
} from '@elite-dangerous-almanac/core/equipment/upgrade-costs';

const costs: PersonalUpgradeCosts = PERSONAL_UPGRADE_COSTS;
costs.suits['utilitysuit']?.['2']?.[0]?.symbol; // -> 'suitschematic'
```

## Properties

### suits

> `readonly` **suits**: `Readonly`\<`Record`\<`"utilitysuit"` \| `"tacticalsuit"` \| `"explorationsuit"`, [`PersonalUpgradeGradeCosts`](../wiki/equipment.upgrade-costs.TypeAlias.PersonalUpgradeGradeCosts)\>\>

Defined in: [src/equipment/upgrade-costs.ts:56](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/equipment/upgrade-costs.ts#L56)

Upgradeable suits keyed by grade-independent family.

***

### weaponGroups

> `readonly` **weaponGroups**: `Readonly`\<`Record`\<[`WeaponUpgradeGroup`](../wiki/equipment.TypeAlias.WeaponUpgradeGroup), [`PersonalUpgradeGradeCosts`](../wiki/equipment.upgrade-costs.TypeAlias.PersonalUpgradeGradeCosts)\>\>

Defined in: [src/equipment/upgrade-costs.ts:60](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/equipment/upgrade-costs.ts#L60)

Handheld-weapon recipes shared by Karma, Takada or Manticore family.
