[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / Power

# Class: Power

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Power.cs:125](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/dotnet/src/EliteDangerousAlmanac/Ships/Power.cs#L125)

What the power plant makes, what the build draws, and which priority groups stay lit when it draws more than the plant makes.

## Remarks

The model is the game's own. Every powered module draws its megawatts continuously, except the ones bolted to a hardpoint. Weapons and most utility fittings only draw while the hardpoints are deployed, which is why a build has two totals. Each module sits in one of five priority groups. When the draw goes over what the plant makes, the game keeps groups powered from group one down, and shuts off the first group whose running total would go over, and everything below it.

Reference implementation: EDCD/Coriolis, `src/app/shipyard/Ship.js`. The algorithm is ported as fact rather than as code. See `ATTRIBUTIONS.md` for credit and licence terms.

## Methods

### Budget()

> `static` **Budget**(`available`, `consumers`): [`PowerBudget`](../wiki/DotNet.Ships.Record.PowerBudget)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Power.cs:158](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/dotnet/src/EliteDangerousAlmanac/Ships/Power.cs#L158)

Works out a build's power budget: what the plant makes, what the modules draw retracted and deployed, and which priority groups survive.

#### Parameters

##### available

`double`

The power the plant generates, in megawatts. It is zero when no plant is fitted, and every group then reads as unpowered.

##### consumers

`IReadOnlyList<`[`PowerConsumer`](../wiki/DotNet.Ships.Record.PowerConsumer)`>`

The power consumers to include. A module switched off is left out of the totals, and the rest fall into their priority group.

#### Returns

[`PowerBudget`](../wiki/DotNet.Ships.Record.PowerBudget)

The build's power budget.

#### Remarks

A group that draws exactly the power available stays online, which matches the game. Only going over shuts anything down.

#### Exceptions

`ArgumentNullException`

`consumers` is `null`.

`ArgumentOutOfRangeException`

The available power, or a consumer's draw, is not a finite number of zero or more.
