[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ShipLoadout

# Class: ShipLoadout

Defined in: [src/ships/ship-loadout.ts:545](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L545)

A fitted ship — read a SLEF export, or assemble a hull from scratch.

## Member index

- **Construct** — [fromSlef](#fromslef), [fromLoadout](#fromloadout), [empty](#empty),
  [default](#default). The constructor is private; every build starts at one of these four.
- **Inspect** — [shipSymbol](#shipsymbol), [shipName](#shipname), [shipIdent](#shipident),
  [unladenMass](#unladenmass), [cargoCapacity](#cargocapacity), [passengerCapacity](#passengercapacity),
  [fuelCapacity](#fuelcapacity), [hullValue](#hullvalue),
  [modulesValue](#modulesvalue), [rebuy](#rebuy), [sourcePurchase](#sourcepurchase), [importOutcomes](#importoutcomes),
  [slots](#slots), [fittedModuleAt](#fittedmoduleat), [fittedModules](#fittedmodules),
  [modulesForSlot](#modulesforslot), [availableBlueprints](#availableblueprints),
  [availableExperimentalEffects](#availableexperimentaleffects), [validation()](#validation).
- **Edit** — [setModule](#setmodule), [removeModule](#removemodule), [repairFixedMount](#repairfixedmount),
  [applyBlueprint](#applyblueprint), [setExperimentalEffect](#setexperimentaleffect),
  [completeEngineeringGrade](#completeengineeringgrade), [setPreEngineeredVariant](#setpreengineeredvariant),
  [clearEngineering](#clearengineering), [setModuleEnabled](#setmoduleenabled), [setModulePriority](#setmodulepriority). Each
  returns `this` unless it reports a result of its own.
- **Analyse** — not here. Jump range, mass, cost, power, heat, mobility, shields,
  armour and firepower live on
  [BuildMetrics](../wiki/ships.Class.BuildMetrics), which reads this build:
  `BuildMetrics.of(build).maxJumpRange()`. The split lets an outfitting editor import
  the editors without the calculations, and a viewer the calculations without the
  editors.
- **Export** — [toLoadoutEvent](#toloadoutevent), [toSlef](#toslef), [toSlefString](#toslefstring).

## Properties against methods

**A property is a fact this build already carries; a method does something.** Every
getter above is an identity, an aggregate figure, or what a capture stated — it
computes nothing, takes no options, and never throws. Everything that does work is a
call: reading the catalogues, enumerating mounts, editing the fit, exporting it, and
every figure on [BuildMetrics](../wiki/ships.Class.BuildMetrics).

The rule makes the split predictable, not harmless. Two of those calls take no
argument and read like facts — [validation()](#validation), which revalidates
the whole fit, and [fittedModules()](#fittedmodules), which allocates and
deeply freezes a fresh snapshot on every call — so they are methods by the rule above
even though a reader may reach for them as properties. **A forgotten `()` still hands
you the function rather than the value**, and in plain JavaScript nothing complains:
`build.fittedModules` is a function reference, `build.fittedModules()` is the list.
TypeScript catches it; a `.js` consumer will not.

## Example

Read a build a player already flies, and ask it what an outfitting screen shows.
Every figure below is one build's — a Krait Phantom explorer. Figures the capture
already stated — `unladenMass` here — are trusted verbatim while the fit they
describe survives import; the rest are computed from the fit.

```ts
import { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';
import { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';
import type { LoadoutEvent } from '@elite-dangerous-almanac/core/ships/slef';

// A `Loadout` line lifted from a player journal, parsed.
declare const event: LoadoutEvent;

const build = ShipLoadout.fromLoadout(event);

build.shipSymbol; // -> 'krait_light'
build.shipName; // -> 'Jenny Longuet'
build.unladenMass; // -> 388.830017   (tonnes)

const metrics = BuildMetrics.of(build);
metrics.maxJumpRange(); // -> 60.5478   (ly, best single jump)
metrics.powerBudget().withinBudget; // -> true
metrics.shieldMetricsResult().value?.strength; // -> 743.12  (MJ)
metrics.armourMetrics().hitPoints; // -> 307.8
```

## Accessors

### cargoCapacity

#### Get Signature

> **get** **cargoCapacity**(): `number`

Defined in: [src/ships/ship-loadout.ts:993](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L993)

Cargo capacity, in tonnes — a capture's `CargoCapacity` on the same terms as
[unladenMass](#unladenmass), otherwise the sum of the fitted racks.

##### Returns

`number`

***

### fuelCapacity

#### Get Signature

> **get** **fuelCapacity**(): [`FuelCapacity`](../wiki/ships.Interface.FuelCapacity)

Defined in: [src/ships/ship-loadout.ts:977](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L977)

Fuel-tank capacities, in tonnes — a capture's `FuelCapacity` on the same terms as
[unladenMass](#unladenmass), otherwise the fitted tanks plus the hull's own reserve.

##### Returns

[`FuelCapacity`](../wiki/ships.Interface.FuelCapacity)

***

### hullValue

#### Get Signature

> **get** **hullValue**(): `number` \| `null`

Defined in: [src/ships/ship-loadout.ts:1047](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L1047)

Hull cost in credits represented by the build, or `null` if unknown.

##### Remarks

This is the live figure, kept coherent with edits: an import's own `HullValue`
until something invalidates it. For the capture's figure as captured — which no
edit changes — read [sourcePurchase](#sourcepurchase).

##### Returns

`number` \| `null`

***

### importOutcomes

#### Get Signature

> **get** **importOutcomes**(): readonly [`LoadoutImportOutcome`](../wiki/ships.TypeAlias.LoadoutImportOutcome)[]

Defined in: [src/ships/ship-loadout.ts:1135](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L1135)

What the import made of this build: the changes it applied, in source order,
followed by the mounts stocked from the hull defaults because the source named
none, in the defaults' own order, followed by what it made of each module's
stated engineering.

##### Remarks

Each entry names the exact slot, and the source identity where the source gave one.
`emptied` means an unknown module was removed from a removable mount; `unfittable`
means a known module that the game fits to no mount was removed; `defaulted`
names the stock article fitted to armour, a core internal, the cargo hatch or the
planetary approach suite, with a `null` `sourceSymbol` when the source named
nothing there at all.
`rerolledEngineering` names a module whose stated `Modifiers` moved no stat it
carries, so the recipe beside them was rolled in their place.

Two entries report no change to the fit at all. `unresolvedEngineering` means the
source stated a recipe and no `Modifiers`, nothing the catalogues carry answers to
it, and that module alone keeps the figures of an unengineered one.
`ambiguousEngineering` means such a block had *two* answers — an ordinary roll and
a catalogued fixed article — and carries the article that was passed over, ready
for [setPreEngineeredVariant](#setpreengineeredvariant) (see [ShipLoadout.fromLoadout](#fromloadout)).

##### Returns

readonly [`LoadoutImportOutcome`](../wiki/ships.TypeAlias.LoadoutImportOutcome)[]

A deeply frozen list. It is empty for builds created with
[ShipLoadout.empty](#empty) or [ShipLoadout.default](#default), and for imports that
needed no normalization and read every stated recipe unambiguously.

***

### modulesValue

#### Get Signature

> **get** **modulesValue**(): `number` \| `null`

Defined in: [src/ships/ship-loadout.ts:1058](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L1058)

Fitted-modules cost in credits represented by the build, or `null` if
unknown — including after an edit or import normalization discarded an import's
figure, since no catalogue records what a replaced module was bought for. Unlike
mass and capacity it is not recomputed from what remains; [sourcePurchase](#sourcepurchase)
keeps the captured figure and [BuildMetrics.buildCost](../wiki/ships.Class.BuildMetrics#buildcost) prices the current fit.

##### Returns

`number` \| `null`

***

### passengerCapacity

#### Get Signature

> **get** **passengerCapacity**(): `number`

Defined in: [src/ships/ship-loadout.ts:1025](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L1025)

Passenger capacity, in berths — the sum of the fitted cabins' `cabinCapacity`, and
`0` for a build carrying no cabin.

##### Remarks

Always computed from the fit, unlike [cargoCapacity](#cargocapacity) and
[fuelCapacity](#fuelcapacity): a journal `Loadout` states no passenger figure to prefer, so
an imported build reports the cabins it lists. Berths are seats, not occupants, and
a passenger is massless, so filling them changes nothing
[BuildMetrics](../wiki/ships.Class.BuildMetrics) calculates.

A cabin serves one class of passenger, and no stat field states which: every cabin
is in the `passengerCabins` family, and `rating` disagrees between the two lines,
the Mk II cabins running one rating better than the Mk I cabins of the same class.
A screen that splits berths into economy, business, first and luxury reads the
`_Class1`–`_Class4` suffix of each fitted cabin's `symbol`, which is that order on
both lines — the Mk II line stopping at business — and does not change with the
display locale.

##### Example

```ts
import { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

// The stock Beluga Liner leaves the yard with two size-6 and two size-4 business
// class cabins.
ShipLoadout.default('BelugaLiner').passengerCapacity; // -> 44
```

##### Returns

`number`

***

### rebuy

#### Get Signature

> **get** **rebuy**(): `number` \| `null`

Defined in: [src/ships/ship-loadout.ts:1068](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L1068)

Insurance rebuy cost in credits represented by the build, or `null` if
unknown. Discarded by an edit or by import normalization for the same reason as
[modulesValue](#modulesvalue), and likewise kept by [sourcePurchase](#sourcepurchase);
[BuildMetrics.buildCost](../wiki/ships.Class.BuildMetrics#buildcost) rebuys the current fit at catalogue prices instead.

##### Returns

`number` \| `null`

***

### shipIdent

#### Get Signature

> **get** **shipIdent**(): `string` \| `null`

Defined in: [src/ships/ship-loadout.ts:948](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L948)

The player-given ID plate, or `null` if the build has none.

##### Returns

`string` \| `null`

***

### shipName

#### Get Signature

> **get** **shipName**(): `string` \| `null`

Defined in: [src/ships/ship-loadout.ts:943](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L943)

The player-given ship name, or `null` if the build has none.

##### Returns

`string` \| `null`

***

### shipSymbol

#### Get Signature

> **get** **shipSymbol**(): `string`

Defined in: [src/ships/ship-loadout.ts:938](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L938)

The hull's internal id, e.g. `"explorer_nx"`.

##### Returns

`string`

***

### sourcePurchase

#### Get Signature

> **get** **sourcePurchase**(): [`SourcePurchaseRecord`](../wiki/ships.Interface.SourcePurchaseRecord) \| `null`

Defined in: [src/ships/ship-loadout.ts:1105](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L1105)

What the capture this build came from said was **paid** for it — a read-only
[SourcePurchaseRecord](../wiki/ships.Interface.SourcePurchaseRecord), or `null` for a build assembled here or imported
from a capture that quoted no credits at all.

##### Remarks

The record is provenance about the source, so it is fixed at import and **survives
every edit**: fit, remove or engineer whatever you like and it still reports the
figures the capture carried, for the modules the capture carried them for. That is
what [hullValue](#hullvalue), [modulesValue](#modulesvalue) and [rebuy](#rebuy) cannot do — they
describe the build in hand, so an edit that invalidates one drops it.

A captured price belongs to one commander's purchase history, discounts included;
the library's own figures are catalogue retail. Export quotes retail unless asked
otherwise — see [LoadoutExportOptions.credits](../wiki/ships.Interface.LoadoutExportOptions#credits).

##### Example

```ts
import { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';
import { getSourceModuleValue } from '@elite-dangerous-almanac/core/ships/source-purchase';

declare const slefJson: string;

const build = ShipLoadout.fromSlef(slefJson);
const paid = build.sourcePurchase!;
paid.hullValue; // -> 189326510, as captured
getSourceModuleValue(paid, 'powerplant')?.value; // -> what that plant cost its owner

build.removeModule('Slot05_Size5');
build.modulesValue;                 // -> null   unavailable after the edit
paid.modulesValue;                  // -> 193541647, the captured figure
```

##### Returns

[`SourcePurchaseRecord`](../wiki/ships.Interface.SourcePurchaseRecord) \| `null`

***

### unladenMass

#### Get Signature

> **get** **unladenMass**(): `number`

Defined in: [src/ships/ship-loadout.ts:961](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L961)

Hull + modules mass with an empty tank and no cargo, in tonnes.

##### Remarks

A capture's own `UnladenMass` stands while the fit it described survives import
(see [fromLoadout](#fromloadout)); otherwise this is the hull's `hullMass` plus every
fitted module's post-engineering mass, and [importOutcomes](#importoutcomes) is the only
report that the figure is the normalized fit's rather than the capture's.

##### Returns

`number`

## Methods

### applyBlueprint()

> **applyBlueprint**(`slotKey`, `blueprintSymbol`, `options`): `this`

Defined in: [src/ships/ship-loadout.ts:1790](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L1790)

Engineer the module in a slot — apply a blueprint (with a grade and quality) and
an optional experimental effect, computing the resulting stat modifiers.

The modifiers are stored on the fitted module with journal-equivalent labels and
Frontier's float32 arithmetic, so the build's own calculations pick them up. The
block keeps the `BlueprintName` you passed. Weapon recipe internals such as
`BurstInterval` are exposed as the derived `RateOfFire` and `DamagePerSecond`
labels a journal writes, and module-specific aliases use the journal spelling too
(`MaximumRange`, `Range`); recipe-only values a journal serializes no label for
stay available through [FittedModule.effectiveStats](../wiki/ships.Interface.FittedModule#effectivestats), which is what keeps
burst and reload-cycle calculations faithful.
A Mercenary hardpoint keeps the experimental state it is sold with when its grade
changes. The caller cannot add, remove or replace that effect.

**Which recipe an id names can depend on the module.** The game writes
`Sensor_LongRange` for both a sensor suite's modification and a utility scanner's,
and the two roll different stats in opposite directions, so the id is resolved
against the module's own menu before anything is computed. Reading a stored block
back means resolving it the same way: `resolveBlueprintForModule` in
`ships/blueprint-journal` is that lookup.

#### Parameters

##### slotKey

`string`

The slot whose module to engineer, matched case-insensitively
(journal spelling).

##### blueprintSymbol

`string`

The blueprint recipe's Frontier symbol, e.g. `"FSD_LongRange"`.

##### options

[`ApplyBlueprintOptions`](../wiki/ships.Interface.ApplyBlueprintOptions)

[ApplyBlueprintOptions](../wiki/ships.Interface.ApplyBlueprintOptions): `grade` (1–5), optional `quality`
(0–1, default 1), and optional `experimental` effect symbol. A nullish
`experimental` means no effect, the same as leaving it out. A Mercenary hardpoint
instead retains its fixed state when this option is absent. Each value is read once,
before anything is checked, so an accessor cannot answer the check and the use
differently.

#### Returns

`this`

`this`, for chaining.

#### Throws

If the slot is empty, or the blueprint/grade/experimental is
unknown, or `quality` is outside `[0, 1]`.

#### Throws

If `slotKey` or `blueprintSymbol` is not a string, `options` is not an
object, or `options.experimentalEffectSymbol` carries a value that is not a string — a nullish
one is no effect, not a wrong type. Also if the fitted module has no stats to
engineer, is final and accepts no further engineering, is not offered the blueprint
by its own menu, is not offered the experimental effect by it, tries to change a
Mercenary hardpoint's fixed effect, or names a fixed event-reward identity — use
[setPreEngineeredVariant](#setpreengineeredvariant) for those. Finally, if the catalogue does not carry
every base stat the recipe modifies: incomplete engineering is rejected rather than
stored as a partial journal modifier block.

#### Example

```ts
import { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';
import { getModuleBySymbol } from '@elite-dangerous-almanac/core/ships/modules';
import { CORE_MODULES } from '@elite-dangerous-almanac/core/ships/modules-core';
import type { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

declare const build: ShipLoadout;

const fsd = getModuleBySymbol('Int_Hyperdrive_Size6_Class5', CORE_MODULES)!;

build.setModule('FrameShiftDrive', fsd)
     .applyBlueprint('FrameShiftDrive', 'FSD_LongRange', {
         grade: 5,
         experimentalEffectSymbol: 'special_fsd_heavy',
     });
BuildMetrics.of(build).maxJumpRange(); // uses the engineered optimal mass
```

***

### availableBlueprints()

> **availableBlueprints**(`slotKey`): readonly [`AvailableBlueprint`](../wiki/ships.Interface.AvailableBlueprint)[]

Defined in: [src/ships/ship-loadout.ts:1347](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L1347)

Return the computable blueprint candidates for a fitted module symbol.

A fitted `BlueprintName` can equal no listed `blueprintSymbol`, because a build can
spell an ordinary recipe generically or as the journal writes it.
`getMenuBlueprintForModule` in `ships/blueprint-menu` finds the listed entry. When it
returns `null`, compare the fitted id as written: a Mercenary recipe is listed under
its own id.

#### Parameters

##### slotKey

`string`

Slot key, matched case-insensitively.

#### Returns

readonly [`AvailableBlueprint`](../wiki/ships.Interface.AvailableBlueprint)[]

Frozen blueprint descriptors: the ordinary engineering menu first, then
bespoke Mercenary upgrade recipes. An `'ordinary'` candidate is available to the
stock module; a `'mercenary'` candidate is purchase-specific. Applying that bespoke
blueprint identifies the matching Mercenary article even though its bare module
symbol does not.
Returns an empty array when the slot is empty, unresolved or final, or the module
symbol has neither route.

#### Throws

If `slotKey` is not a string.

#### Example

```ts
import type { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

declare const build: ShipLoadout;

build.availableBlueprints('FrameShiftDrive').map(({ blueprintSymbol }) => blueprintSymbol);
```

***

### availableExperimentalEffects()

> **availableExperimentalEffects**(`slotKey`): readonly `string`[]

Defined in: [src/ships/ship-loadout.ts:1372](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L1372)

Return the computable experimental effects offered to a fitted module.

#### Parameters

##### slotKey

`string`

Slot key, matched case-insensitively.

#### Returns

readonly `string`[]

Frozen Frontier effect ids in engineering-menu order, or an empty array
when the slot is empty, unresolved, final, has no experimental menu, or holds a
Mercenary hardpoint with a fixed experimental state.

#### Throws

If `slotKey` is not a string.

#### Example

```ts
import type { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

declare const build: ShipLoadout;

build.availableExperimentalEffects('FrameShiftDrive');
// -> ['special_fsd_heavy', ...]
```

***

### clearEngineering()

> **clearEngineering**(`slotKey`): `this`

Defined in: [src/ships/ship-loadout.ts:2513](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L2513)

Strip engineering from a slot's module,
restoring its base stats.

#### Parameters

##### slotKey

`string`

The slot to de-engineer, matched case-insensitively (journal
spelling).

#### Returns

`this`

`this`, for chaining. A no-op if the slot is empty or unmodified.

#### Throws

If `slotKey` is not a string, or the fitted article is final
pre-engineered and its baked engineering cannot be removed.

#### Remarks

Clearing a Mercenary article removes its purchase-exclusive blueprint identity.
Its [FittedModule.preEngineeredVariant](../wiki/ships.Interface.FittedModule#preengineeredvariant) then reads `null`.

***

### completeEngineeringGrade()

> **completeEngineeringGrade**(`slotKey`): [`EngineeringNormalizationResult`](../wiki/ships.TypeAlias.EngineeringNormalizationResult)

Defined in: [src/ships/ship-loadout.ts:2237](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L2237)

Recompute the fitted module's current engineering identity at quality `1`.

Imported modifier values remain authoritative until this method is called. An
ordinary or Mercenary recipe is rerolled through the package calculator; a fixed
reward rebuilds its hand-authored modifiers and optional effect without losing its
purchase identity. A refusal never changes the loadout.

A block that names a blueprint and grade but states no `Modifiers` at all is rolled
here too, even at quality `1`, so a completed roll cannot stay stock. On an imported
build such a block is one [ShipLoadout.fromLoadout](#fromloadout) did not roll: a catalogued
article it fitted instead, whose fixed modifiers this spells out unless the article
is final; a Mercenary article that moves nothing it can state — the purchase
pre-engineering no registry publishes, with no baked effect over it — which this
refuses; or a recipe nothing answered to, which this refuses for the reason the
import could not roll it. A stated modifier array, empty or partial, is left alone
at quality `1`, so a Mercenary article whose baked effect does move a stat answers
`unchanged`: it arrives at quality `1` already stating everything it moves.

#### Parameters

##### slotKey

`string`

The engineered slot, matched case-insensitively.

#### Returns

[`EngineeringNormalizationResult`](../wiki/ships.TypeAlias.EngineeringNormalizationResult)

A frozen result identifying a normalized, unchanged or unsupported state.

#### Throws

If `slotKey` is not a string.

#### Example

```ts
import { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

const partial = ShipLoadout.default('SideWinder').applyBlueprint(
    'FrameShiftDrive',
    'FSD_LongRange',
    { grade: 5, quality: 0.42 },
);
const imported = ShipLoadout.fromLoadout(partial.toLoadoutEvent());
imported.completeEngineeringGrade('FrameShiftDrive').kind; // -> 'normalized'
imported.fittedModuleAt('FrameShiftDrive')?.engineering?.Quality; // -> 1
```

***

### fittedModuleAt()

> **fittedModuleAt**(`slotKey`): [`FittedModule`](../wiki/ships.Interface.FittedModule) \| `null`

Defined in: [src/ships/ship-loadout.ts:1275](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L1275)

A deeply frozen, point-in-time view of the module in a slot.

#### Parameters

##### slotKey

`string`

Slot key, matched case-insensitively.

#### Returns

[`FittedModule`](../wiki/ships.Interface.FittedModule) \| `null`

A detached, frozen view, or `null` when the slot is empty or unknown.

#### Throws

If `slotKey` is not a string.

***

### fittedModules()

> **fittedModules**(): readonly [`FittedModule`](../wiki/ships.Interface.FittedModule)[]

Defined in: [src/ships/ship-loadout.ts:1311](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L1311)

Every fitted module as a deeply frozen point-in-time view.

#### Returns

readonly [`FittedModule`](../wiki/ships.Interface.FittedModule)[]

Detached module snapshots in the order the build carries them. The array
and every nested record are frozen; query again after an edit for current state.

#### Example

```ts
import type { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

declare const build: ShipLoadout;

build.fittedModules().map((module) => `${module.slot}: ${module.symbol}`);
```

***

### modulesForSlot()

> **modulesForSlot**(`slotKey`): [`OutfittingModule`](../wiki/ships.Interface.OutfittingModule)[]

Defined in: [src/ships/ship-loadout.ts:1415](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L1415)

The modules that fit a given slot — its size, kind and any restriction all
satisfied, with candidates that would worsen a one-per-ship or module-count limit
omitted.

#### Parameters

##### slotKey

`string`

The slot key to fit, matched case-insensitively (journal spelling).

#### Returns

[`OutfittingModule`](../wiki/ships.Interface.OutfittingModule)[]

The fitting modules, in complete-catalogue order.

#### Remarks

This is the outfitting *offer*, so the [grantOnly](../wiki/ships.Interface.OutfittingModule#grantonly)
articles are never in it: each is a second identity for a module the game already
sells — `Int_Engine_Size2_Class1_free` is the 2E Thrusters — and listing both puts
the same article on the screen twice, once with no price. A build that already
carries one keeps it; only the choices are filtered.

The Cargo Hatch is absent for the same reason it cannot be removed: it is part of
the hull. The source registry files it under the `internal` category — which is
why [INTERNAL\_MODULES](../wiki/ships.modules-internal.Variable.INTERNAL_MODULES) carries it
— but the hull is built with one and the fixed `CargoHatch` mount is the only
place it goes, so no mount this method describes accepts it.

An [unfittable](../wiki/ships.Interface.OutfittingModule#unfittable) module is absent too: the
game fits it to no mount.

#### Throws

If the hull has no slot with that key.

#### Throws

If `slotKey` is not a string.

#### Example

```ts
import { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

ShipLoadout.empty('Anaconda').modulesForSlot('FrameShiftDrive');
```

***

### removeModule()

> **removeModule**(`slotKey`): `this`

Defined in: [src/ships/ship-loadout.ts:1683](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L1683)

Empty a slot.

#### Parameters

##### slotKey

`string`

The slot key to clear, matched case-insensitively (journal
spelling).

#### Returns

`this`

`this`, for chaining. Clearing an already-empty removable slot is a no-op.

#### Throws

If `slotKey` is not a string.

#### Throws

If the slot is the built-in cargo hatch; is a required
core or armour mount; or removing the module would worsen a per-ship module-count
excess. Required mounts may be replaced with [setModule](#setmodule) but cannot be
emptied.

***

### repairFixedMount()

> **repairFixedMount**(`slotKey`): [`FixedMountRepairResult`](../wiki/ships.TypeAlias.FixedMountRepairResult)

Defined in: [src/ships/ship-loadout.ts:1460](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L1460)

Refit a fixed mount from this hull's stock loadout.

#### Parameters

##### slotKey

`string`

Fixed slot key, matched case-insensitively.

#### Returns

[`FixedMountRepairResult`](../wiki/ships.TypeAlias.FixedMountRepairResult)

A frozen [FixedMountRepairResult](../wiki/ships.TypeAlias.FixedMountRepairResult). Refusals leave the build unchanged.

#### Remarks

This is the repair path for the mounts [setModule](#setmodule) does not expose as ordinary
edits — in practice the built-in cargo hatch. The stock article keeps the mount's
`On`, `Priority` and `Health` and none of the replaced module's engineering or
captured value, as import normalization does. Every entry point already fills these
mounts, so a build this package produced answers `unchanged`.

#### Throws

If `slotKey` is not a string.

#### Throws

If a known hull has no slot with that key.

#### Example

```ts
import type { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

declare const imported: ShipLoadout;
imported.repairFixedMount('CargoHatch').status; // -> 'unchanged'
```

***

### setExperimentalEffect()

> **setExperimentalEffect**(`slotKey`, `experimental`): [`ExperimentalEffectMutationResult`](../wiki/ships.TypeAlias.ExperimentalEffectMutationResult)

Defined in: [src/ships/ship-loadout.ts:2012](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L2012)

Add, replace or remove only the fitted module's experimental effect.

Ordinary engineering is recomputed at its current blueprint, grade and quality.
A fixed reward instead retains its hand-authored modifiers and
purchase identity while the requested effect is composed with them. Refused edits
leave the build unchanged and return stable structured data.

A Mercenary hardpoint keeps the experimental state it is sold with. An effect cannot
be added, removed or replaced at any grade. Re-stating the same state is a no-op.

#### Parameters

##### slotKey

`string`

The engineered slot, matched case-insensitively.

##### experimental

`string` \| `null`

Experimental-effect symbol, or `null` to remove the effect.

#### Returns

[`ExperimentalEffectMutationResult`](../wiki/ships.TypeAlias.ExperimentalEffectMutationResult)

A frozen result identifying an update, no-op or lossless refusal.

#### Throws

If `slotKey` or a non-null `experimental` is not a string.

#### Example

```ts
import type { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

declare const build: ShipLoadout;

build.setExperimentalEffect('FrameShiftDrive', 'special_fsd_heavy');
build.setExperimentalEffect('FrameShiftDrive', null);
```

***

### setModule()

> **setModule**(`slotKey`, `module`): `this`

Defined in: [src/ships/ship-loadout.ts:1564](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L1564)

Fit a module into a slot, replacing whatever is there.

#### Parameters

##### slotKey

`string`

The slot key to fit into, matched case-insensitively (journal
spelling). An occupied slot keeps the key the build already spells it with, so
fitting into an import never renames one of its mounts.

##### module

[`OutfittingModule`](../wiki/ships.Interface.OutfittingModule)

The module to fit (resolve it from a catalogue first, e.g. with
[getModuleBySymbol](../wiki/ships.Function.getModuleBySymbol)). The complete record is snapshotted, so a result from
`getPreEngineeredStats` or a record you adjusted yourself keeps its stats — but it
must name an article the built-in catalogue carries, and it may not drop that
article's `mass`, `cargoCapacity`, `cabinCapacity` or `fuelCapacity`, which every
build sums, nor state one as anything but a finite number.

#### Returns

`this`

`this`, for chaining.

#### Remarks

This is an incremental editor: every call must avoid worsening the current build's
module-count excess, so fit an allowance-increasing module before the weapons it
permits. Use [ShipLoadout.fromLoadout](#fromloadout) to consume a complete snapshot
instead, where order does not matter.

Fitting is a fresh mount: the slot's `On`, `Priority` and `Health` are reset. Set
them again if your screen keeps a priority group across a swap.

#### Throws

If the hull has no slot with that key.

#### Throws

If `slotKey` is not a string, or `module` fails any of the
conditions above — null/undefined (e.g. a `getModuleBySymbol` miss), not an
outfitting module, an uncatalogued symbol, or a missing or non-finite summed stat.

#### Throws

If the module does not fit the slot (wrong kind, too
large, or a restriction the module does not satisfy), conflicts with a one-per-ship
family already fitted elsewhere, or worsens a per-ship module-count excess.

#### Example

```ts
import type { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

declare const build: ShipLoadout;

import { getModuleBySymbol } from '@elite-dangerous-almanac/core/ships/modules';
import { CORE_MODULES } from '@elite-dangerous-almanac/core/ships/modules-core';
const fsd = getModuleBySymbol('Int_Hyperdrive_Size6_Class5', CORE_MODULES)!;
const tank = getModuleBySymbol('Int_FuelTank_Size6_Class3', CORE_MODULES)!;
build.setModule('FrameShiftDrive', fsd).setModule('Slot01_Size7', tank);
```

***

### setModuleEnabled()

> **setModuleEnabled**(`slotKey`, `on`): `this`

Defined in: [src/ships/ship-loadout.ts:2552](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L2552)

Switch a fitted module on or off.

#### Parameters

##### slotKey

`string`

The slot's journal key, e.g. `"PowerPlant"`, matched
case-insensitively.

##### on

`boolean`

`true` to power it, `false` to switch it off.

#### Returns

`this`

`this`, for chaining.

#### Throws

If the slot is empty.

#### Throws

If `slotKey` is not a string.

#### Example

```ts
import type { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

declare const build: ShipLoadout;

build.setModuleEnabled('TinyHardpoint6', false); // an unpowered heat sink
```

***

### setModulePriority()

> **setModulePriority**(`slotKey`, `priority`): `this`

Defined in: [src/ships/ship-loadout.ts:2568](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L2568)

Set a fitted module's power-priority group.

#### Parameters

##### slotKey

`string`

The slot's journal key, matched case-insensitively.

##### priority

`number`

The journal's **zero-based** group, `0`–`4`. The outfitting
panel, and [BuildMetrics.powerBudget](../wiki/ships.Class.BuildMetrics#powerbudget)'s
`bands[].priority`, number the same five groups `1`–`5`.

#### Returns

`this`

`this`, for chaining.

#### Throws

If the slot is empty, or `priority` is not an integer in `[0, 4]`.

#### Throws

If `slotKey` is not a string.

***

### setPreEngineeredVariant()

> **setPreEngineeredVariant**(`slotKey`, `variant`): `this`

Defined in: [src/ships/ship-loadout.ts:2439](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L2439)

Fit a pre-engineered variant into a slot, replacing whatever is there.

The variant's fixed stats and journal engineering block are resolved together.
Articles carry `Level`, `Quality: 1`, any baked experimental effect and their fixed
modifiers. Because the variant names its base module, a decorative identity cannot
be applied to an unrelated damage-bearing module.
The block states exactly what the article moves, so it always agrees with
[getPreEngineeredJournalModifiers](../wiki/ships.Function.getPreEngineeredJournalModifiers) for the same variant, and the module's
[effectiveStats](../wiki/ships.Interface.FittedModule#effectivestats) resolve to the figures it
states — including a rate of fire, which no recipe names and both the block and the
stats derive from the article's firing cycle. A Mercenary variant uses its observed
fixed stat block when one is available. Otherwise, it keeps the stock catalogue
stats apart from its baked experimental effect and states only that effect's
modifiers. An article that moves no stat at all carries no `Modifiers` key, rather
than an empty array claiming it changes none.

#### Parameters

##### slotKey

`string`

The slot key to fit into, matched case-insensitively.

##### variant

[`PreEngineeredVariant`](../wiki/ships.Interface.PreEngineeredVariant)

The pre-engineered catalogue variant to fit.

#### Returns

`this`

`this`, for chaining.

#### Throws

If `variant` is not a pre-engineered variant or one of its
authored modifier labels cannot be resolved for its base module.

#### Throws

If no catalogue row matches the supplied module, blueprint,
grade, experimental effect and acquisition route.

#### Throws

If the variant's base module does not fit the slot or
violates a fitted-module limit.

#### Example

```ts
import { getPreEngineeredVariants } from '@elite-dangerous-almanac/core/ships/pre-engineered';
import { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

const festive = getPreEngineeredVariants('Hpt_FlakMortar_Turret_Medium')
    .find((variant) => variant.blueprintSymbol === 'Decorative_Red')!;
const build = ShipLoadout.empty('Krait_MkII')
    .setPreEngineeredVariant('MediumHardpoint1', festive);
build.fittedModuleAt('MediumHardpoint1')?.effectiveStats?.damage; // -> 0.34
```

***

### slots()

> **slots**(`kind?`): readonly [`LoadoutSlot`](../wiki/ships.TypeAlias.LoadoutSlot)[]

Defined in: [src/ships/ship-loadout.ts:1235](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L1235)

Frozen point-in-time views of the hull's mounts in outfitting-panel order.

#### Parameters

##### kind?

[`SlotKind`](../wiki/ships.TypeAlias.SlotKind)

Optionally keep only one mount kind. Omit it for every mount.

#### Returns

readonly [`LoadoutSlot`](../wiki/ships.TypeAlias.LoadoutSlot)[]

Detached, frozen slot views. Repeated reads for the same `kind` reuse the
same snapshots until a state-changing edit.

#### Example

```ts
import { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

const emptyHardpoints = ShipLoadout.empty('Sidewinder').slots('hardpoint');
emptyHardpoints.every((slot) => slot.module === null); // true
```

***

### toLoadoutEvent()

> **toLoadoutEvent**(`options?`): [`LoadoutEvent`](../wiki/ships.Interface.LoadoutEvent)

Defined in: [src/ships/ship-loadout.ts:2626](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L2626)

This build as a journal `Loadout` event — the `data` half of a SLEF entry.

#### Parameters

##### options?

[`LoadoutExportOptions`](../wiki/ships.Interface.LoadoutExportOptions) = `{}`

Module ordering and how sparse to be about power state.

#### Returns

[`LoadoutEvent`](../wiki/ships.Interface.LoadoutEvent)

A fresh event. Every top-level figure is **recomputed** from the hull and
the fitted modules rather than echoed from whatever an import supplied — the one
exception being the credits, when `credits: 'source'` asks for the capture's own.
Any figure that cannot be worked out is **left out** rather than emitted as a stale
or zero value — SLEF requires nothing beyond `Ship` and `Modules`.

Credits are quoted at **retail** by default: the bare hull's `hullCost` plus every
fitted module's catalogue list price, with `Rebuy` 5% of the two. A source's own
`HullValue` / `ModulesValue` / `Value` figures are deliberately not quoted here,
because they record one commander's purchase history — the Deep Black's modules
are all about 12.25% off list — and purchase discounts are not a property of the build.
They are not lost either: pass `credits: 'source'` to export the
[sourcePurchase](#sourcepurchase) record instead, as provenance rather than as a price.

#### Example

```ts
import type { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

declare const build: ShipLoadout;

const event = build.toLoadoutEvent();
event.MaxJumpRange; // recomputed, not the exporter's claim
event.HullValue;    // the catalogue's list price

build.toLoadoutEvent({ credits: 'source' }).HullValue; // what the capture paid
```

***

### toSlef()

> **toSlef**(`options`): [`Slef`](../wiki/ships.TypeAlias.Slef)

Defined in: [src/ships/ship-loadout.ts:2670](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L2670)

This build as a one-entry SLEF export.

#### Parameters

##### options

[`SlefExportOptions`](../wiki/ships.Interface.SlefExportOptions)

Ordering, power state, and the envelope header.

#### Returns

[`Slef`](../wiki/ships.TypeAlias.Slef)

The export. Several builds travel together as
`toSlef([a.toLoadoutEvent(), b.toLoadoutEvent()])` using the function of the same
name from `./slef`.

***

### toSlefString()

> **toSlefString**(`options`): `string`

Defined in: [src/ships/ship-loadout.ts:2687](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L2687)

This build as SLEF JSON — ready to write to a file or put on the clipboard.

#### Parameters

##### options

[`SlefExportOptions`](../wiki/ships.Interface.SlefExportOptions)

As [toSlef](#toslef), plus `indent` (compact by default).

#### Returns

`string`

#### Example

```ts
import type { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

declare const build: ShipLoadout;

build.toSlefString({ header: { appName: 'MyApp', appVersion: '1.0.0' } });
```

***

### validation()

> **validation**(): [`LoadoutValidation`](../wiki/ships.Interface.LoadoutValidation)

Defined in: [src/ships/ship-loadout.ts:1168](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L1168)

Structural validity and operational completeness of this build.

#### Returns

[`LoadoutValidation`](../wiki/ships.Interface.LoadoutValidation)

The validation report, recomputed from the current fit on every call.

#### Remarks

`valid` asks whether the fit is legal: a module in a nonexistent or incompatible
slot, a duplicated exclusive family, a module count past the build's allowance, or
a ship heavier than its own thrusters can move makes it `false`. `complete` asks
that *and* whether armour and the seven core mounts are filled — every build fills
those, so on a build the two answers agree. Neither question reports import
normalization, so read [importOutcomes](#importoutcomes) beside them.

The thruster rule weighs the fitted thrusters' post-engineering `maxMass` against
what the ship comes to at each load it can reach without being re-fitted:
[unladenMass](#unladenmass) alone, then with a full [main tank](#fuelcapacity), then
with a full [hold](#cargocapacity) as well. The lightest of those that is
already too heavy is what gets reported, always as an error: the game refuses a
fit whose thrusters cannot move it at any of those loads, a full hold included.
[BuildMetrics.mobilityMetricsResult](../wiki/ships.Class.BuildMetrics#mobilitymetricsresult) reports
a speed of zero at the load in question.

A capture may state a mass nobody can weigh — a negative `UnladenMass`, or an
engineering modifier that drives a rating below zero. Neither is refused here:
this method reports a build rather than rejecting one, so an unweighable figure is
left out and the rule it feeds simply does not run. The figure itself is still
reported, as a thrown one, by whichever [BuildMetrics](../wiki/ships.Class.BuildMetrics)
calculation reads it.

***

### default()

> `static` **default**(`shipSymbol`): `ShipLoadout`

Defined in: [src/ships/ship-loadout.ts:915](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L915)

Start a new build with the modules supplied on a stock ship.

#### Parameters

##### shipSymbol

`string`

The hull's internal symbol, e.g. `"SideWinder"`
(case-insensitive).

#### Returns

`ShipLoadout`

A complete, ready-to-edit stock loadout. The build is independent of the
frozen shared catalogue: edits affect this instance only.

#### Throws

If `shipSymbol` is not a string, or no default loadout exists
for that hull.

#### Remarks

This batteries-included factory resolves calculations through the complete module
catalogue already used by `ShipLoadout`. If only the stock slot/module identities
are needed, `getDefaultLoadout` from `./default-loadouts` avoids that cost.

#### Example

```ts
import { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

const stock = ShipLoadout.default('SideWinder');
stock.validation().complete; // -> true
stock.fittedModuleAt('FrameShiftDrive')?.symbol;
// -> 'Int_Hyperdrive_Size2_Class1'
```

***

### empty()

> `static` **empty**(`shipSymbol`): `ShipLoadout`

Defined in: [src/ships/ship-loadout.ts:866](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L866)

Start a new build for a hull with only its stock core modules fitted.

#### Parameters

##### shipSymbol

`string`

The hull's internal symbol, e.g. `"Anaconda"`
(case-insensitive).

#### Returns

`ShipLoadout`

A loadout on the hull's stock bulkhead, core internals and cargo hatch,
with every hardpoint, utility mount and optional internal left open. Use
[default](#default) for a build that also carries the hull's stock weapons and
optional internals.

#### Throws

If `shipSymbol` is not a string, or no hull with that symbol
has a known slot layout.

#### Example

```ts
import { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';

ShipLoadout.empty('Sidewinder').slots('hardpoint').length; // -> 2
```

***

### fromLoadout()

> `static` **fromLoadout**(`event`): `ShipLoadout`

Defined in: [src/ships/ship-loadout.ts:710](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L710)

Build from a bare journal `Loadout` event (the `data` half of a SLEF entry).

#### Parameters

##### event

[`LoadoutEvent`](../wiki/ships.Interface.LoadoutEvent)

A `Loadout` event object.

#### Returns

`ShipLoadout`

The loadout.

#### Remarks

Capture and instance state (`timestamp`, `ShipID`, `HullHealth`, `Hot`) and
engineering provenance (`Engineer`, `EngineerID`, `BlueprintID`) stay out of the
durable build. A pre-engineered article — a reward, a Mercenary purchase, a
Guardian weapon — is identified where the capture's evidence names one uniquely,
and the catalogue's stat block then supplies the values the capture omits; the
capture's own modifiers stay authoritative over it.

**A recipe stated without `Modifiers` is rolled.** A journal writes the modifier
block beside the recipe, but SLEF permits stating the recipe alone and Inara does,
so such a block is materialised here at the grade and quality it states — otherwise
the module would report that it is engineered while publishing the figures of one
that is not. Where the module's own engineering menu offers the recipe, the block
is read as an ordinary roll of it, even if a fixed article of that module carries
the same blueprint at the same grade — a reading [importOutcomes](#importoutcomes) reports as
`ambiguousEngineering`, carrying the article passed over so
[setPreEngineeredVariant](#setpreengineeredvariant) can take the other one. A Mercenary article is read
as its own article at the grade it was bought at, and as that purchase climbed by
its bespoke recipe above it. Where the menu does not offer the recipe, no ordinary
roll could have written the block, so a single catalogued article answering to it
is fitted. Where neither answers, the module keeps unengineered figures and
[importOutcomes](#importoutcomes) reports the slot as `unresolvedEngineering`.

**A stated modifier block that moves nothing is replaced by the roll.** A block
naming only stats the module has no value for describes some other module, and
preserving it would publish unengineered figures under an engineered block, so the
recipe stated beside it is rolled instead and the slot is reported as
`rerolledEngineering`. Every block that moves at least one stat this module carries
stays exactly as the source wrote it: a capture's own figures are what the game
reported, and outrank anything recomputed here.

Modules are imported as one complete snapshot, so their order does not affect
per-ship count allowances. An entry stands as the event stated it when the mount
can hold the article the catalogue resolves, when its slot is a known cosmetic or
hull-geometry key (`PaintJob`, `ShipCockpit`, a numbered decal, …), or when it is
the built-in cargo hatch. Everything else is normalized, and every change is
recorded by [importOutcomes](#importoutcomes): an unresolved module in a removable mount is
discarded, and so is an [OutfittingModule.unfittable](../wiki/ships.Interface.OutfittingModule#unfittable) module, which the game
fits to no mount, while armour, the seven core internals, the cargo hatch and the
planetary approach suite are filled from the hull defaults whenever the event left
no article that mount can hold — an unresolved symbol, a resolved one the mount
refuses, and no entry at all are corrected alike, each keeping the source's `On`,
`Priority` and `Health`. Every other removable mount may stand empty, so an article
*it* refuses stays where the event put it and is reported by
[validation()](#validation) instead.

**The approach suite is stocked because silence about it is not a decision.** Every
hull is supplied with the advanced suite, which is weightless and draws no power, so
no build gains by shedding one — while an exporter that carries no such mount, as
Inara does not, writes no entry for it either. The suite therefore joins the mounts
an absent entry fills rather than empties. It stays removable afterwards, so a build
that really does fly without one is one [removeModule](#removemodule) away.

Normalization makes the captured aggregates untrustworthy, so they are dropped:
[unladenMass](#unladenmass), [cargoCapacity](#cargocapacity) and [fuelCapacity](#fuelcapacity) are recomputed
from the fit that remains, [modulesValue](#modulesvalue) and [rebuy](#rebuy) read `null`, and
[sourcePurchase](#sourcepurchase) still reports what the capture stated. A mount stocked from
*absence* is the exception and every figure stands: the bulkhead and the cargo hatch
are free and weightless, and the approach suite is weightless and costs 500 Cr —
too little to drop a commander's whole purchase record over, so the credit figures
may understate the fit by that much and no more.

Use this factory rather than replaying a complete loadout through the incremental
[setModule](#setmodule) editor.

#### Throws

If the event is not shaped like one. What is checked is the
structure a build is assembled from and the fields that name things in it: `event`
must be an object with an array of module objects in `Modules`, each carrying a
string `Slot` and `Item`, no two claiming the same slot; `event.Ship` must name a
known hull; an `Engineering` block must be an object and its `Modifiers` an array
of objects each carrying a string `Label`, whenever the key is there at all; that
block's `BlueprintName` and `ExperimentalEffect` must be strings when they carry a
value. A modifier's `Label` is required rather than checked-when-present because it
is the only thing saying which stat moved. Every remaining field — every number,
every flag, a modifier's value beside its label — is trusted, so use
[ShipLoadout.fromSlef](#fromslef) (or [parseSlef](../wiki/ships.Function.parseSlef)) for input you did not produce,
which reports all of them.

***

### fromSlef()

> `static` **fromSlef**(`input`, `index?`): `ShipLoadout`

Defined in: [src/ships/ship-loadout.ts:609](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L609)

Build from a SLEF export.

#### Parameters

##### input

`unknown`

The SLEF JSON string, or an already-parsed SLEF object (see
[parseSlef](../wiki/ships.Function.parseSlef) for accepted shapes).

##### index?

`number` = `0`

Which entry to take when the export holds several builds.
Defaults to the first.

#### Returns

`ShipLoadout`

The loadout for that entry.

#### Remarks

Module normalization follows [ShipLoadout.fromLoadout](#fromloadout); inspect
[importOutcomes](#importoutcomes) for modules that were emptied or defaulted, and for stated
engineering it could not resolve.

#### Throws

If `input` is a string that is not valid JSON.

#### Throws

If the export holds no usable loadout, `index` is out of range,
or the selected entry names a hull absent from the catalogue.
