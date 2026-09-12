[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / PreEngineeredCatalogue

# Class: PreEngineeredCatalogue

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/PreEngineered.cs:116](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/b109b30aecbc40b708eafa608d2606e565c6f6ef/dotnet/src/EliteDangerousAlmanac/Ships/PreEngineered.cs#L116)

The pre-engineered module catalogue: the outfitting rows bought or received already modified, each paired with the base module it fits as and the engineering identity baked in.

## Remarks

A pre-engineered module has no symbol of its own. The game sells an ordinary module with engineering already applied, so a journal loadout reports the base symbol plus an engineering block. This catalogue supplies the link that would otherwise be missing: which stock modules exist in a pre-engineered form, and with what fixed engineering state.

One base module can appear more than once, because the medium Seeker Missile Rack is sold or awarded in several flavours. Look variants up with [`VariantsFor`](../wiki/DotNet.Ships.Class.PreEngineeredCatalogue#variantsfor) rather than assuming there is one.

A Mercenary article is bought at grade 1 and its bespoke recipe starts at grade 2; price the remaining upgrade with [`BlueprintCosts.FindClimbCost`](../wiki/DotNet.Ships.Class.BlueprintCosts#findclimbcost). A community-goal or tech-broker article instead names a fixed reward, and its blueprint identifier grants no recipe to the stock module.

## Properties

### All

> `static` **All**: `IReadOnlyList<`[`PreEngineeredVariant`](../wiki/DotNet.Ships.Record.PreEngineeredVariant)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/PreEngineered.cs:125](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/b109b30aecbc40b708eafa608d2606e565c6f6ef/dotnet/src/EliteDangerousAlmanac/Ships/PreEngineered.cs#L125)

Every pre-engineered module variant, whether purchased, unlocked or awarded.

#### Remarks

It omits the pre-engineered Guardian module rewards whose variant details have no traceable source.

## Methods

### IsPreEngineered()

> `static` **IsPreEngineered**(`symbol`): `bool`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/PreEngineered.cs:142](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/b109b30aecbc40b708eafa608d2606e565c6f6ef/dotnet/src/EliteDangerousAlmanac/Ships/PreEngineered.cs#L142)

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

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/PreEngineered.cs:136](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/b109b30aecbc40b708eafa608d2606e565c6f6ef/dotnet/src/EliteDangerousAlmanac/Ships/PreEngineered.cs#L136)

Every pre-engineered variant of one base module.

#### Parameters

##### symbol

`string?`

A module symbol, such as `Hpt_BasicMissileRack_Fixed_Medium`. Leading and trailing whitespace and case are ignored, so a raw journal value passes straight in.

#### Returns

`IReadOnlyList<`[`PreEngineeredVariant`](../wiki/DotNet.Ships.Record.PreEngineeredVariant)`>`

Every variant of that module, in catalogue order. It is empty rather than `null` when the module has no known pre-engineered form.
