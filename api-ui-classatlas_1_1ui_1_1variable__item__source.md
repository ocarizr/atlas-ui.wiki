# atlas::ui::variable_item_source

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/virtual_source.hpp#L66)

Exact variable-height prefix index; O(N) source storage is separate from realization.

- [atlas::ui::item_source](api-ui-classatlas_1_1ui_1_1item__source)

## Public Func

<a name="classatlas_1_1ui_1_1variable__item__source_1a7f0a2ef088570287cce29d88bea81426"></a>

### `variable_item_source`

```cpp
atlas::ui::variable_item_source::variable_item_source(std::span< const item_description > items, std::shared_ptr< std::pmr::memory_resource > memory={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/virtual_source.hpp#L69)

Copy a validated immutable index.

<a name="classatlas_1_1ui_1_1variable__item__source_1a64b40a4172dbbfbd7a4951b6e671ed71"></a>

### `count`

```cpp
std::size_t atlas::ui::variable_item_source::count() const noexcept override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/virtual_source.hpp#L72)

Number of logical rows.

<a name="classatlas_1_1ui_1_1variable__item__source_1ac4f2a429a04a3c6bc04951cf06741966"></a>

### `extent`

```cpp
float atlas::ui::variable_item_source::extent() const noexcept override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/virtual_source.hpp#L73)

Sum of exact supplied heights.

<a name="classatlas_1_1ui_1_1variable__item__source_1a7a5f4fc3f91b8930e0b0811391347df6"></a>

### `item`

```cpp
logical_item atlas::ui::variable_item_source::item(std::size_t index) const override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/virtual_source.hpp#L74)

Checked prefix geometry lookup.

<a name="classatlas_1_1ui_1_1variable__item__source_1a9fc544a670faca5a07f0ca0036db72b9"></a>

### `find`

```cpp
std::optional< std::size_t > atlas::ui::variable_item_source::find(item_key key) const override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/virtual_source.hpp#L75)

Logarithmic key lookup.

<a name="classatlas_1_1ui_1_1variable__item__source_1af4fe019f48efbcd8b7d175386dc44018"></a>

### `locate`

```cpp
std::size_t atlas::ui::variable_item_source::locate(float position) const override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/virtual_source.hpp#L76)

Logarithmic half-open extent lookup.

