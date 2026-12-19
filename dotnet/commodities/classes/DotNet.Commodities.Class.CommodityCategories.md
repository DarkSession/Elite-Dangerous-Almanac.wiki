[EliteDangerousAlmanac](../wiki/DotNet.API) / [Commodities](../wiki/DotNet.Commodities) / CommodityCategories

# Class: CommodityCategories

Defined in: [dotnet/src/EliteDangerousAlmanac/Commodities/CommodityCategory.cs:69](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Commodities/CommodityCategory.cs#L69)

Reads and writes the in-game spelling of a [`CommodityCategory`](../wiki/DotNet.Commodities.Enumeration.CommodityCategory).

## Remarks

Three groups are two words in the game — consumer items, industrial materials and legal drugs — so the member name and the in-game name differ. Use these members whenever a group has to reach a user interface or arrive from a market payload.

## Methods

### DisplayName()

> `static` **DisplayName**(`category`): `string`

Defined in: [dotnet/src/EliteDangerousAlmanac/Commodities/CommodityCategory.cs:97](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Commodities/CommodityCategory.cs#L97)

The in-game name of a group, such as `"Consumer Items"`.

#### Parameters

##### category

`this` [`CommodityCategory`](../wiki/DotNet.Commodities.Enumeration.CommodityCategory)

The group to name.

#### Returns

`string`

The in-game name.

#### Exceptions

`ArgumentOutOfRangeException`

`category` is not a member.

### TryParse()

> `static` **TryParse**(`name`, `category`): `bool`

Defined in: [dotnet/src/EliteDangerousAlmanac/Commodities/CommodityCategory.cs:107](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Commodities/CommodityCategory.cs#L107)

Reads a group from its in-game name or its member name.

#### Parameters

##### name

`string?`

The group name, such as `Legal Drugs`.

##### category

`out` [`CommodityCategory`](../wiki/DotNet.Commodities.Enumeration.CommodityCategory)

The group the name denotes, when the answer is `true`.

#### Returns

`bool`

`true` when the name denotes a group.

#### Remarks

Leading and trailing whitespace and case are ignored.
