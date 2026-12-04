[EliteDangerousAlmanac](../wiki/DotNet.API) / [Localization](../wiki/DotNet.Localization) / GameLocales

# Class: GameLocales

Defined in: [dotnet/src/EliteDangerousAlmanac/Localization/GameLocale.cs:51](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/dotnet/src/EliteDangerousAlmanac/Localization/GameLocale.cs#L51)

Reads a [`GameLocale`](../wiki/DotNet.Localization.Enumeration.GameLocale) from the tag an application holds.

## Methods

### TryParse()

> `static` **TryParse**(`tag`, `locale`): `bool`

Defined in: [dotnet/src/EliteDangerousAlmanac/Localization/GameLocale.cs:73](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/dotnet/src/EliteDangerousAlmanac/Localization/GameLocale.cs#L73)

Reads the language one BCP 47 tag selects.

#### Parameters

##### tag

`string?`

The tag, such as `de` or `de-DE`. Case is ignored, an underscore stands for a hyphen, and a regional or script subtag is dropped.

##### locale

`out` [`GameLocale`](../wiki/DotNet.Localization.Enumeration.GameLocale)

The language the tag selects, when the answer is `true`.

#### Returns

`bool`

`true` where the catalogues carry the language the tag names.
