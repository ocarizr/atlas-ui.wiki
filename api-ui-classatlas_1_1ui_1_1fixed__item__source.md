# atlas::ui::fixed_item_source

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui/include/atlas/ui/virtual_source.hpp#L43)

Constant-storage source for immutable one-based keys and a nominal uniform height.

- [atlas::ui::item_source](api-ui-classatlas_1_1ui_1_1item__source)

## Public Func

<a name="classatlas_1_1ui_1_1fixed__item__source_1a05749c8098b8b057a29cf1ef34607b8d"></a>

### `fixed_item_source`

```cpp
atlas::ui::fixed_item_source::fixed_item_source(fixed_item_options options)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui/include/atlas/ui/virtual_source.hpp#L46)

Validate numeric precision/range.

<a name="classatlas_1_1ui_1_1fixed__item__source_1a61c52227961c3f5b023ce153a1608743"></a>

### `count`

```cpp
std::size_t atlas::ui::fixed_item_source::count() const noexcept override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui/include/atlas/ui/virtual_source.hpp#L47)

Return the configured count.

<a name="classatlas_1_1ui_1_1fixed__item__source_1ad9b8fbb5b04f5e46ec4125bb5d91110f"></a>

### `extent`

```cpp
float atlas::ui::fixed_item_source::extent() const noexcept override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui/include/atlas/ui/virtual_source.hpp#L48)

Count multiplied by exact row height.

<a name="classatlas_1_1ui_1_1fixed__item__source_1ae67842c7d65e987fad7b7dda736637dc"></a>

### `item`

```cpp
logical_item atlas::ui::fixed_item_source::item(std::size_t index) const override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui/include/atlas/ui/virtual_source.hpp#L49)

Arithmetic position and stable key.

<a name="classatlas_1_1ui_1_1fixed__item__source_1a17591aa13d12fdc4c9d13a40f1647d5c"></a>

### `find`

```cpp
std::optional< std::size_t > atlas::ui::fixed_item_source::find(item_key key) const override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui/include/atlas/ui/virtual_source.hpp#L51)

Constant-time identity lookup.

<a name="classatlas_1_1ui_1_1fixed__item__source_1a14ad2909bb3726e44c9684dd6fa4af34"></a>

### `locate`

```cpp
std::size_t atlas::ui::fixed_item_source::locate(float position) const override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui/include/atlas/ui/virtual_source.hpp#L52)

Half-open range lookup.

