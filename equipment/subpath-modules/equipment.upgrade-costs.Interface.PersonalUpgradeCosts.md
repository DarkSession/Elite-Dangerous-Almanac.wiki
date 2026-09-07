[@elite-dangerous-almanac/core](../wiki/modules) / [equipment/upgrade-costs](../wiki/equipment.upgrade-costs) / PersonalUpgradeCosts

# Interface: PersonalUpgradeCosts

Defined in: [src/equipment/upgrade-costs.ts:54](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/equipment/upgrade-costs.ts#L54)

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

Defined in: [src/equipment/upgrade-costs.ts:56](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/equipment/upgrade-costs.ts#L56)

Upgradeable suits keyed by grade-independent family.

***

### weaponGroups

> `readonly` **weaponGroups**: `Readonly`\<`Record`\<[`WeaponUpgradeGroup`](../wiki/equipment.TypeAlias.WeaponUpgradeGroup), [`PersonalUpgradeGradeCosts`](../wiki/equipment.upgrade-costs.TypeAlias.PersonalUpgradeGradeCosts)\>\>

Defined in: [src/equipment/upgrade-costs.ts:60](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/equipment/upgrade-costs.ts#L60)

Handheld-weapon recipes shared by Karma, Takada or Manticore family.
