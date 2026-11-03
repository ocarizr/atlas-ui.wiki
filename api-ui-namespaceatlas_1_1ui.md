# atlas::ui

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/c02a746d8a62c119bb4d1b93e04ccdc02cfdfd81/libs/ui/include/atlas/ui/commands.hpp#L15)



- [atlas::ui::command_batch](api-ui-classatlas_1_1ui_1_1command__batch)

- [atlas::ui::command_buffer](api-ui-classatlas_1_1ui_1_1command__buffer)

- [atlas::ui::command_conflict](api-ui-structatlas_1_1ui_1_1command__conflict)

- [atlas::ui::command_limits](api-ui-structatlas_1_1ui_1_1command__limits)

- [atlas::ui::element_handle](api-ui-structatlas_1_1ui_1_1element__handle)

- [atlas::ui::element_tree](api-ui-classatlas_1_1ui_1_1element__tree)

- [atlas::ui::invalidation](api-ui-structatlas_1_1ui_1_1invalidation)

- [atlas::ui::property_write](api-ui-structatlas_1_1ui_1_1property__write)

- [atlas::ui::requested_properties](api-ui-structatlas_1_1ui_1_1requested__properties)

- [atlas::ui::tree_limits](api-ui-structatlas_1_1ui_1_1tree__limits)

## Enum

<a name="commands_8hpp_1a8ec5356fcc73d1d1b326bbaa96abecca"></a>

### `property`

```cpp
property
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c02a746d8a62c119bb4d1b93e04ccdc02cfdfd81/libs/ui/include/atlas/ui/commands.hpp#L29)

Initial absolute property vocabulary; actions and relative deltas are separate contracts.

<a name="commands_8hpp_1a8ec5356fcc73d1d1b326bbaa96abeccaaeaae26a6fb20ed3ef54fb23bfa0b1fcc"></a>

#### `width`

Finite nonnegative requested width.

<a name="commands_8hpp_1a8ec5356fcc73d1d1b326bbaa96abeccaab435e227d5dd201e1768b2bcb2e0aa81"></a>

#### `height`

Finite nonnegative requested height.

<a name="commands_8hpp_1a8ec5356fcc73d1d1b326bbaa96abeccaaa44359421a97c76c01b5dd673f421fdd"></a>

#### `opacity`

Finite normalized opacity in [0, 1].

<a name="commands_8hpp_1a8ec5356fcc73d1d1b326bbaa96abeccaa46cf0e59759c9b7f1112ca4b174343ef"></a>

#### `visible`

Boolean visibility request.

## Typedef

<a name="commands_8hpp_1abfbb305613c39c00f080ca6e5d64041a"></a>

### `property_value`

```cpp
using atlas::ui::property_value = std::variant<float, bool>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c02a746d8a62c119bb4d1b93e04ccdc02cfdfd81/libs/ui/include/atlas/ui/commands.hpp#L37)

Validated against the selected property.

