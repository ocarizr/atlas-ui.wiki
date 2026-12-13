# atlas::ui_content::entry_context

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L87)

Borrowed only during serial create/refresh; factories must not mutate other owners.

## Public Func

<a name="classatlas_1_1ui__content_1_1entry__context_1aa8f246f123ce14582c8175656d780f5c"></a>

### `entry_context`

```cpp
atlas::ui_content::entry_context::entry_context(detail::entry_draft &state)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L90)

Internal staging facade.

<a name="classatlas_1_1ui__content_1_1entry__context_1af61415e296383fa028f9f459ca6b906c"></a>

### `tree`

```cpp
ui::element_tree & atlas::ui_content::entry_context::tree() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L91)

Private unpublished tree.

<a name="classatlas_1_1ui__content_1_1entry__context_1a71c9485d15f5aee3835915b601350988"></a>

### `input`

```cpp
ui::input_session & atlas::ui_content::entry_context::input() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L92)

Configure draft-local navigation and semantic metadata.

<a name="classatlas_1_1ui__content_1_1entry__context_1a092f23667ec19fc0b9399442a117d0cc"></a>

### `root`

```cpp
ui::element_handle atlas::ui_content::entry_context::root() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L93)

Draft root of this entry only.

<a name="classatlas_1_1ui__content_1_1entry__context_1a379367629527df7c0e9003e83870afd9"></a>

### `source`

```cpp
const mvvm::collection_view & atlas::ui_content::entry_context::source() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L94)

Immutable candidate capture.

<a name="classatlas_1_1ui__content_1_1entry__context_1a2362e191fd626ff896ca120701ada1a9"></a>

### `item`

```cpp
std::optional< mvvm::item_handle > atlas::ui_content::entry_context::item() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L95)

Complete present identity or absent state.

<a name="classatlas_1_1ui__content_1_1entry__context_1a28f15f0f4716e03e2ae3033a04b5673f"></a>

### `ticket`

```cpp
entry_ticket atlas::ui_content::entry_context::ticket() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L96)

Future publication ticket, invalid until commit.

<a name="classatlas_1_1ui__content_1_1entry__context_1acc997910d57e4f84cce86eabc6004ba2"></a>

### `name`

```cpp
void atlas::ui_content::entry_context::name(std::string id, ui::element_handle target)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L97)

Create-only scoped descendant name.

<a name="classatlas_1_1ui__content_1_1entry__context_1ab1828073fefa3df598ddb9ef88f9e16d"></a>

### `find`

```cpp
ui::element_handle atlas::ui_content::entry_context::find(std::string_view id) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L98)

Resolve a scoped name into the draft.

<a name="classatlas_1_1ui__content_1_1entry__context_1a23b0dd5e5e5af0b56807e1c5986e51e5"></a>

### `set`

```cpp
void atlas::ui_content::entry_context::set(ui::element_handle target, ui::property property, ui::property_value value)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L99)

Queue one checked draft-only property write.

<a name="classatlas_1_1ui__content_1_1entry__context_1ad190f52630f74f47add40a01d6d0215d"></a>

### `bind`

```cpp
void atlas::ui_content::entry_context::bind(ui::element_handle target, std::shared_ptr< ui::input_handler > handler, ui::interaction_options options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L101)

Create-only input registration.

<a name="classatlas_1_1ui__content_1_1entry__context_1a16f17f8f3a6e9e25b848920d34225367"></a>

### `retain`

```cpp
void atlas::ui_content::entry_context::retain(std::shared_ptr< void > resource)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L103)

Create-only bounded RAII ownership.

<a name="classatlas_1_1ui__content_1_1entry__context_1a58951ab5214639ee4b70688de51999ce"></a>

### `resource`

```cpp
std::shared_ptr< void > atlas::ui_content::entry_context::resource(std::size_t index) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L104)

Borrow retained entry state.

