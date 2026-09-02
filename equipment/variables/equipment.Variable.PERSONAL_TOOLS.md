[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / PERSONAL\_TOOLS

# Variable: PERSONAL\_TOOLS

> `const` **PERSONAL\_TOOLS**: readonly [`PersonalTool`](../wiki/equipment.Interface.PersonalTool)[]

Defined in: [src/equipment/tools.ts:92](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/tools.ts#L92)

Every suit tool, in catalogue order.

## Remarks

The Reduced Tool Battery Consumption suit modification halves the `toolEnergyDrain`
stat, which is this catalogue's `powerUsage` and the Energylink's
`overloadPowerUsage`. It leaves `dischargeRate` alone, which is why the two carry
separate names: pass the base a factor applies to, and the discharge rate can never
pick one up.

## Examples

```ts
import { PERSONAL_TOOLS } from '@elite-dangerous-almanac/core/equipment/tools';
PERSONAL_TOOLS[0]?.name; // -> 'Energylink'
```

```ts
import { applyPersonalModifiers } from '@elite-dangerous-almanac/core/equipment/engineering';
import { getPersonalModification } from '@elite-dangerous-almanac/core/equipment/modifications';
import { getPersonalToolById } from '@elite-dangerous-almanac/core/equipment/tools';

const recipe = getPersonalModification('suit_reducedtoolbatteryconsumption');
const cutter = getPersonalToolById('arc-cutter');
applyPersonalModifiers('toolEnergyDrain', cutter?.powerUsage ?? 0, recipe?.modifiers ?? []);
// -> 0.075
```
