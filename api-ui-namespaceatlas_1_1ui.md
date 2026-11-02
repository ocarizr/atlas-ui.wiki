# atlas::ui

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/6dfcc0614d220f2c0d64b0387fd095cbe29441f4/libs/ui/include/atlas/ui/commands.hpp#L15)



- [atlas::ui::element_handle](api-ui-structatlas_1_1ui_1_1element__handle)

- [atlas::ui::property_write](api-ui-structatlas_1_1ui_1_1property__write)

- [atlas::ui::command_conflict](api-ui-structatlas_1_1ui_1_1command__conflict)

- [atlas::ui::command_limits](api-ui-structatlas_1_1ui_1_1command__limits)

- [atlas::ui::command_batch](api-ui-classatlas_1_1ui_1_1command__batch)

- [atlas::ui::command_buffer](api-ui-classatlas_1_1ui_1_1command__buffer)

## Enum

<a name="commands_8hpp_1a8ec5356fcc73d1d1b326bbaa96abecca"></a>

### `property`

```cpp
property
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6dfcc0614d220f2c0d64b0387fd095cbe29441f4/libs/ui/include/atlas/ui/commands.hpp#L26)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/6dfcc0614d220f2c0d64b0387fd095cbe29441f4/libs/ui/include/atlas/ui/commands.hpp#L34)

Validated against the selected property.

