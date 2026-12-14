# atlas::ui_content::entry_ticket

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L70)

Never use a physical handle alone to validate a delayed item completion.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1entry__ticket_1a55aec5c73af219abf9562f493dce442a"></a>

### `session`

```cpp
std::uint64_t atlas::ui_content::entry_ticket::session = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L72)

Unique generator session lifetime.

<a name="structatlas_1_1ui__content_1_1entry__ticket_1a9060abdfae8a21055c029b582958908a"></a>

### `host`

```cpp
std::size_t atlas::ui_content::entry_ticket::host = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L73)

Session-local host identity.

<a name="structatlas_1_1ui__content_1_1entry__ticket_1ab3b521b1918f284c9084b28a9f0f5753"></a>

### `generation`

```cpp
std::uint64_t atlas::ui_content::entry_ticket::generation = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L74)

Burned on every attempted new binding.

<a name="structatlas_1_1ui__content_1_1entry__ticket_1a60219cf9145ec10c8bf170af3a37011f"></a>

### `item`

```cpp
std::optional<mvvm::item_handle> atlas::ui_content::entry_ticket::item {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L75)

Absent is distinct from an empty field value.

<a name="structatlas_1_1ui__content_1_1entry__ticket_1a41f3a1fdf472ea051099762489f5fb91"></a>

### `empty_slot`

```cpp
std::size_t atlas::ui_content::entry_ticket::empty_slot = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L76)

Meaningful only for absent fixed cells.

<a name="structatlas_1_1ui__content_1_1entry__ticket_1a7b580ff0986e0b1096d594b38baf1cb4"></a>

### `root`

```cpp
ui::element_handle atlas::ui_content::entry_ticket::root {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L77)

Published physical root generation.

## Public Func

<a name="structatlas_1_1ui__content_1_1entry__ticket_1ac164112954e468b2c074b431acf0ac76"></a>

### `operator==`

```cpp
bool atlas::ui_content::entry_ticket::operator==(const entry_ticket &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L78)

Complete binding identity.

