[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / toSlef

# Function: toSlef()

> **toSlef**(`data`, `header`): [`Slef`](../wiki/ships.TypeAlias.Slef)

Defined in: [src/ships/slef.ts:614](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/slef.ts#L614)

Wrap one or more loadouts in SLEF envelopes.

## Parameters

### data

[`LoadoutEvent`](../wiki/ships.Interface.LoadoutEvent) \| readonly [`LoadoutEvent`](../wiki/ships.Interface.LoadoutEvent)[]

A single `Loadout` event or several. Several travel in one export as
separate entries, which is what the format's array top level is for.

### header

[`SlefHeader`](../wiki/ships.Interface.SlefHeader)

Which exporting app to credit. SLEF attribution belongs to the
application producing the export, so callers must provide its name and version.

## Returns

[`Slef`](../wiki/ships.TypeAlias.Slef)

The export, one entry per loadout, in the order given.

## Throws

If `data` is empty, or the header or any loadout does not match
the record shape. Every entry is checked with the same guards [parseSlef](../wiki/ships.Function.parseSlef)
applies, so anything this returns is guaranteed to parse back.

## Example

```ts
import type { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';
import { stringifySlef, toSlef } from '@elite-dangerous-almanac/core/ships/slef';

declare const build: ShipLoadout;

const slef = toSlef(build.toLoadoutEvent(), { appName: 'MyApp', appVersion: '1.2.0' });
stringifySlef(slef); // -> '[{"header":{...},"data":{...}}]'
```
