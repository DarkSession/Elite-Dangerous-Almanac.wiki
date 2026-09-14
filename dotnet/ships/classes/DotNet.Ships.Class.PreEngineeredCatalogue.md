[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / PreEngineeredCatalogue

# Class: PreEngineeredCatalogue

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/PreEngineered.cs:118](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/362210e98b334cd7575d0734301c66c8bd2d17bd/dotnet/src/EliteDangerousAlmanac/Ships/PreEngineered.cs#L118)

The pre-engineered module catalogue: the outfitting rows bought or received already modified, each paired with the base module it fits as and the engineering identity baked in.

## Remarks

A pre-engineered module has no symbol of its own. The game sells an ordinary module with engineering already applied, so a journal loadout reports the base symbol plus an engineering block. This catalogue supplies the link that would otherwise be missing: which stock modules exist in a pre-engineered form, and with what fixed engineering state.

One base module can appear more than once, because the medium Seeker Missile Rack is sold or awarded in several flavours. Look variants up with [`VariantsFor`](../wiki/DotNet.Ships.Class.PreEngineeredCatalogue#variantsfor) rather than assuming there is one.

A Mercenary article is bought at grade 1. A measured bespoke recipe starts at grade 2. Price the remaining upgrade with [`BlueprintCosts.FindClimbCost`](../wiki/DotNet.Ships.Class.BlueprintCosts#findclimbcost). It returns `null` when numeric grades and costs are not measured. A community-goal or tech-broker article instead names a fixed reward, and its blueprint identifier grants no recipe to the stock module.

## Properties

### All

> `static` **All**: `IReadOnlyList<`[`PreEngineeredVariant`](../wiki/DotNet.Ships.Record.PreEngineeredVariant)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/PreEngineered.cs:127](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/362210e98b334cd7575d0734301c66c8bd2d17bd/dotnet/src/EliteDangerousAlmanac/Ships/PreEngineered.cs#L127)

Every pre-engineered module variant, whether purchased, unlocked or awarded.

#### Remarks

It omits the pre-engineered Guardian module rewards whose variant details have no traceable source.

## Methods

### IsPreEngineered()

> `static` **IsPreEngineered**(`symbol`): `bool`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/PreEngineered.cs:144](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/362210e98b334cd7575d0734301c66c8bd2d17bd/dotnet/src/EliteDangerousAlmanac/Ships/PreEngineered.cs#L144)

Whether a module has at least one known pre-engineered form.

#### Parameters

##### symbol

`string?`

A module symbol. Whitespace and case are ignored.

#### Returns

`bool`

`true` when [`VariantsFor`](../wiki/DotNet.Ships.Class.PreEngineeredCatalogue#variantsfor) answers anything.

### VariantsFor()

> `static` **VariantsFor**(`symbol`): `IReadOnlyList<`[`PreEngineeredVariant`](../wiki/DotNet.Ships.Record.PreEngineeredVariant)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/PreEngineered.cs:138](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/362210e98b334cd7575d0734301c66c8bd2d17bd/dotnet/src/EliteDangerousAlmanac/Ships/PreEngineered.cs#L138)

Every pre-engineered variant of one base module.

#### Parameters

##### symbol

`string?`

A module symbol, such as `Hpt_BasicMissileRack_Fixed_Medium`. Leading and trailing whitespace and case are ignored, so a raw journal value passes straight in.

#### Returns

`IReadOnlyList<`[`PreEngineeredVariant`](../wiki/DotNet.Ships.Record.PreEngineeredVariant)`>`

Every variant of that module, in catalogue order. It is empty rather than `null` when the module has no known pre-engineered form.
