# atlas::localization::message

[Library index](library-localization)

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/localization/include/atlas/localization/definition.hpp#L32)

One authored key is either a literal or a complete plural message with an other form.

## Public Attrib

<a name="structatlas_1_1localization_1_1message_1a9a0abb8b7e4b869ccac31c2a1a78777d"></a>

### `key`

```cpp
std::string atlas::localization::message::key
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/localization/include/atlas/localization/definition.hpp#L34)

Stable case-sensitive content identity.

<a name="structatlas_1_1localization_1_1message_1af1a535da67105279cf174ba7cf9a9af0"></a>

### `text`

```cpp
std::optional<std::string> atlas::localization::message::text
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/localization/include/atlas/localization/definition.hpp#L35)

Literal, including an intentionally empty string.

<a name="structatlas_1_1localization_1_1message_1a4979c3ee07fc4fd51888c6c1b8c375c5"></a>

### `forms`

```cpp
std::array<std::optional<std::string>, 6> atlas::localization::message::forms {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/localization/include/atlas/localization/definition.hpp#L36)

Indexed by [plural_category](api-localization-namespaceatlas_1_1localization#definition_8hpp_1aafa1748579923b5601019cbf94ae6211).

