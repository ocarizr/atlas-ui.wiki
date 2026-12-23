# atlas::localization::language

[Library index](library-localization)

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/localization/include/atlas/localization/definition.hpp#L40)

Missing keys in a language fall back through parent tags and the explicit default.

## Public Attrib

<a name="structatlas_1_1localization_1_1language_1ab93da8483a4c724213148fa5b6723288"></a>

### `tag`

```cpp
std::string atlas::localization::language::tag
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/localization/include/atlas/localization/definition.hpp#L42)

BCP-47 language tag, canonicalized to ASCII lowercase.

<a name="structatlas_1_1localization_1_1language_1acb234f9a29a108c63699bef673e75a5f"></a>

### `direction`

```cpp
text_direction atlas::localization::language::direction = text_direction::left_to_right
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/localization/include/atlas/localization/definition.hpp#L43)

Base paragraph direction.

<a name="structatlas_1_1localization_1_1language_1ab48d5b3faef4ae1596dbd539b2207b5d"></a>

### `messages`

```cpp
std::vector<message> atlas::localization::language::messages
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/localization/include/atlas/localization/definition.hpp#L44)

Unique keys within this language.

