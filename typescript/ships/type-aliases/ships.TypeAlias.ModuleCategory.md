[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ModuleCategory

# Type Alias: ModuleCategory

> **ModuleCategory** = `"core"` \| `"internal"` \| `"hardpoint"` \| `"utility"`

Defined in: [src/ships/modules.ts:91](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/modules.ts#L91)

Frontier's outfitting category — which kind of slot a module fits.

- `core` — the core internals every hull must fit (armour, power plant, thrusters,
  frame shift drive, life support, power distributor, sensors, fuel tank). Frontier's
  own registry calls this category "standard"; it is named for the slots it fills,
  which are the same seven [CoreSlotType](../wiki/ships.TypeAlias.CoreSlotType)s plus armour. A fuel tank is a `core`
  module that also fits an optional slot.
- `internal` — optional internals (cargo racks, shield generators, fuel scoops,
  passenger cabins, limpet and planetary controllers, …). The registry also files two
  kinds of article here that no optional slot takes: the built-in Cargo Hatch, which
  fits the hull's own fixed `CargoHatch` mount, and the Guardian hybrid power plants
  and distributors, which carry a core [slot](../wiki/ships.Interface.OutfittingModule#slot) and fit
  only that core mount.
- `hardpoint` — the weapons and tools mounted on a hardpoint.
- `utility` — the small utility-mount fittings (chaff, heat sinks, point defence,
  shield boosters, scanners).
