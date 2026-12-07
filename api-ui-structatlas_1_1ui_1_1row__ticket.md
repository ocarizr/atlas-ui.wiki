# atlas::ui::row_ticket

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/9bc7d4b120a2473cf908a4eab90f7fbf7b2b0c38/libs/ui/include/atlas/ui/virtual_list.hpp#L15)

Validate late completions on the owner before applying any row-specific data.

## Public Attrib

<a name="structatlas_1_1ui_1_1row__ticket_1abedfdee6a36186dccc746d097cdb64a4"></a>

### `key`

```cpp
item_key atlas::ui::row_ticket::key = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9bc7d4b120a2473cf908a4eab90f7fbf7b2b0c38/libs/ui/include/atlas/ui/virtual_list.hpp#L17)

Stable logical identity.

<a name="structatlas_1_1ui_1_1row__ticket_1ac581d5185b6bd46710ca7f7c5ef70e90"></a>

### `generation`

```cpp
std::uint64_t atlas::ui::row_ticket::generation = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9bc7d4b120a2473cf908a4eab90f7fbf7b2b0c38/libs/ui/include/atlas/ui/virtual_list.hpp#L18)

Burned on every attempted binding, including failed attempts.

<a name="structatlas_1_1ui_1_1row__ticket_1a650494da1e1bc05e874760f0492459fc"></a>

### `root`

```cpp
element_handle atlas::ui::row_ticket::root {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9bc7d4b120a2473cf908a4eab90f7fbf7b2b0c38/libs/ui/include/atlas/ui/virtual_list.hpp#L19)

Physical identity, never sufficient alone for async validation.

## Public Func

<a name="structatlas_1_1ui_1_1row__ticket_1af4b5b447d76c7891f3a2b1cbd9167781"></a>

### `operator==`

```cpp
bool atlas::ui::row_ticket::operator==(const row_ticket &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9bc7d4b120a2473cf908a4eab90f7fbf7b2b0c38/libs/ui/include/atlas/ui/virtual_list.hpp#L20)

Compare all binding identity fields.

