# atlas::localization::resolved_text

[Library index](library-localization)

[Source](https://github.com/ocarizr/atlas-ui/blob/c8d1bb0ef29c8d8b289082988c735e325455c6a5/libs/localization/include/atlas/localization/context.hpp#L25)

Owned resolution remains usable after reload, language change or context destruction.

## Public Attrib

<a name="structatlas_1_1localization_1_1resolved__text_1acecf51092d9167bdc24fe8c24fd9a385"></a>

### `text`

```cpp
std::string atlas::localization::resolved_text::text
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c8d1bb0ef29c8d8b289082988c735e325455c6a5/libs/localization/include/atlas/localization/context.hpp#L27)

UTF-8 message; plural selection does not interpolate parameters.

<a name="structatlas_1_1localization_1_1resolved__text_1a969b58d34b9359f1a91c53d11cae6d04"></a>

### `locale`

```cpp
std::string atlas::localization::resolved_text::locale
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c8d1bb0ef29c8d8b289082988c735e325455c6a5/libs/localization/include/atlas/localization/context.hpp#L28)

Translation locale, including when fallback supplied the text.

<a name="structatlas_1_1localization_1_1resolved__text_1afe82422dfd0a1f15a8bf568e48a2404b"></a>

### `direction`

```cpp
text_direction atlas::localization::resolved_text::direction {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c8d1bb0ef29c8d8b289082988c735e325455c6a5/libs/localization/include/atlas/localization/context.hpp#L29)

Direction of the actual translation.

<a name="structatlas_1_1localization_1_1resolved__text_1ada2db8d1cb081be59e81e3d6bf116901"></a>

### `revision`

```cpp
std::uint64_t atlas::localization::resolved_text::revision = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c8d1bb0ef29c8d8b289082988c735e325455c6a5/libs/localization/include/atlas/localization/context.hpp#L30)

Published context generation.

