[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / validateLoadout

# Function: validateLoadout()

> **validateLoadout**(`input`): [`LoadoutValidation`](../wiki/ships.Interface.LoadoutValidation)

Defined in: [src/ships/loadout-validation.ts:311](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/loadout-validation.ts#L311)

Validate a resolved fitted build without importing any catalogue.

## Parameters

### input

[`LoadoutValidationInput`](../wiki/ships.Interface.LoadoutValidationInput)

Hull layout and resolved module classifications, and optionally what
the assembled ship weighs.

## Returns

[`LoadoutValidation`](../wiki/ships.Interface.LoadoutValidation)

Structural validity, operational completeness, and diagnostics.

## Remarks

Every rule but one reads the structure alone. The exception is
`thrusterMassExceeded`: state [LoadoutValidationInput.mass](../wiki/ships.Interface.LoadoutValidationInput#mass) and the fitted
thrusters' [ValidationModule.thrusterMaxMass](../wiki/ships.Interface.ValidationModule#thrustermaxmass), and a ship too heavy for its own
thrusters is reported, because above that rating the thruster curve contributes
nothing and the ship does not move at all.

The rating is weighed against each [ThrusterLoad](../wiki/ships.TypeAlias.ThrusterLoad) the input can state, and the
lightest load that is already too heavy is the one reported. A ship that cannot move
`dry` or `unladen` is an error — it cannot leave a pad, where the tank is always
full. One that only fails `laden` is a warning, and leaves the build both valid and
complete: the hold is the one load a pilot chooses.

## Example

```ts
import { validateLoadout } from '@elite-dangerous-almanac/core/ships/loadout-validation';

const result = validateLoadout({ shipSymbol: 'CustomHull', slots: [], modules: [] });
result.valid; // -> true: no impossible fit was claimed
result.complete; // -> true: the supplied layout has no required mounts

const overloaded = validateLoadout({
    shipSymbol: 'CustomHull',
    slots: [],
    mass: { dry: 60.6, fuel: 25 },
    modules: [
        {
            slot: 'MainEngines',
            symbol: 'Int_Engine_Size2_Class1',
            requiresKnownSlot: false,
            fitError: null,
            thrusterMaxMass: 72,
        },
    ],
});
overloaded.valid; // -> false
overloaded.issues[0]?.code; // -> 'thrusterMassExceeded'
overloaded.issues[0]?.params?.load; // -> 'unladen': it is the full tank that sinks it
```

## Throws

If `input.slots` is not an array.

## Throws

If a figure in `input.mass`, or a module's `thrusterMaxMass`, is
present and is not a finite number of zero or more.
