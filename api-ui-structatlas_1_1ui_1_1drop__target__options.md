# atlas::ui::drop_target_options

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui/include/atlas/ui/drag_drop.hpp#L69)

Explicit typed drop policy; missing configuration never accepts a drop.

## Public Attrib

<a name="structatlas_1_1ui_1_1drop__target__options_1a9b4d2941499766b2acd341b07e8175e7"></a>

### `types`

```cpp
std::vector<std::string> atlas::ui::drop_target_options::types
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui/include/atlas/ui/drag_drop.hpp#L71)

Exact type keys, at most 32.

<a name="structatlas_1_1ui_1_1drop__target__options_1a47c7ae8bdc1818b5dca5f3ae743be8c8"></a>

### `operations`

```cpp
drag_operations atlas::ui::drop_target_options::operations = drag_operations::copy
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui/include/atlas/ui/drag_drop.hpp#L72)

Accepted transfer capabilities.

