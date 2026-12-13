[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / AmmunitionCapacity

# Interface: AmmunitionCapacity

Defined in: [src/ships/ammunition.ts:42](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/ammunition.ts#L42)

What a module holds when fully rearmed, as [ammunitionCapacity](../wiki/ships.Function.ammunitionCapacity) reports it.

## Properties

### clipSize

> `readonly` **clipSize**: `number`

Defined in: [src/ships/ammunition.ts:52](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/ammunition.ts#L52)

Rounds a full magazine holds — the catalogue's `clipSize`, and the largest
`AmmoInClip` a journal can report for this module.

#### Remarks

`0` on a module with **no magazine**, whose whole capacity is the reserve and is
drawn from directly: an AFMU carries 3600 repair units and no clip to load them
into, and reports `{ clipSize: 0, hopper: 3600 }`.

***

### hopper

> `readonly` **hopper**: `number`

Defined in: [src/ships/ammunition.ts:59](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/ammunition.ts#L59)

Reserve rounds behind the magazine — the catalogue's `ammoMaximum`, and the largest
`AmmoInHopper` a journal can report. It does **not** include the magazine, exactly
as the journal's own field does not. `Infinity` when nothing limits it (see
[unlimited](#unlimited)).

***

### total

> `readonly` **total**: `number`

Defined in: [src/ships/ammunition.ts:61](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/ammunition.ts#L61)

Rounds carried when fully rearmed — `clipSize + hopper`. `Infinity` when [unlimited](#unlimited).

***

### unlimited

> `readonly` **unlimited**: `boolean`

Defined in: [src/ships/ammunition.ts:73](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/ammunition.ts#L73)

Whether the reserve is unlimited — the record states a magazine but no reserve to
refill it from, which in the catalogues is the mining Abrasion Blaster (both the
fixed and the turreted record). Exactly `hopper === Infinity`.

#### Remarks

A reserve of **zero** is a different answer and reads as one: a Mk II Plasma Shock
Accelerator carries no reserve behind its 18-round magazine, and Plasma Slug drives a
rail gun's reserve to zero because the weapon then reloads from the ship's fuel —
which is a tank this does not model, not an unlimited hopper.
