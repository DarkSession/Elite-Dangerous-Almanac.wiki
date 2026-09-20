[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / permitLockedSystemForAddress

# Function: permitLockedSystemForAddress()

> **permitLockedSystemForAddress**(`address`): [`PermitLockedSystem`](../wiki/astro.Interface.PermitLockedSystem) \| `null`

Defined in: [src/astro/permit-locked-systems.ts:98](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/astro/permit-locked-systems.ts#L98)

Find an individually permit-locked system by its system address.

## Parameters

### address

[`SystemAddressInput`](../wiki/astro.TypeAlias.SystemAddressInput)

A `bigint` from this library, a safe integer from a normally
parsed journal event, or a decimal string from persisted JSON. Unsafe numbers,
non-integers and malformed strings yield `null` rather than risking a rounded
address comparison.

## Returns

[`PermitLockedSystem`](../wiki/astro.Interface.PermitLockedSystem) \| `null`

The frozen catalogue record, or `null` when the address is invalid or
not individually permit-locked.

## Example

```ts
import { permitLockedSystemForAddress } from '@elite-dangerous-almanac/core/astro/permit-locked-systems';

declare const event: { SystemAddress: number }; // an `FSDJump` line, parsed

permitLockedSystemForAddress(event.SystemAddress)?.name; // -> 'Sol'
permitLockedSystemForAddress('10477373803')?.name;       // -> 'Sol'
```
