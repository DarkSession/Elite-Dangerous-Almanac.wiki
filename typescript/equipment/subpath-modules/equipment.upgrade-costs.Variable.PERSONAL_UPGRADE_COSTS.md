[@elite-dangerous-almanac/core](../wiki/modules) / [equipment/upgrade-costs](../wiki/equipment.upgrade-costs) / PERSONAL\_UPGRADE\_COSTS

# Variable: PERSONAL\_UPGRADE\_COSTS

> `const` **PERSONAL\_UPGRADE\_COSTS**: [`PersonalUpgradeCosts`](../wiki/equipment.upgrade-costs.Interface.PersonalUpgradeCosts)

Defined in: [src/equipment/upgrade-costs.ts:77](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/equipment/upgrade-costs.ts#L77)

All Pioneer Supplies personal-equipment upgrade recipes.

## Remarks

Suit recipes are keyed by the same grade-independent family used by `getSuitByFamily`.
Weapon recipes are shared by the Karma, Takada and Manticore upgrade groups recorded
on `PERSONAL_WEAPONS`.

## Example

```ts
import { PERSONAL_UPGRADE_COSTS } from '@elite-dangerous-almanac/core/equipment/upgrade-costs';
PERSONAL_UPGRADE_COSTS.suits.utilitysuit['2'][0]?.symbol; // -> 'suitschematic'
```
