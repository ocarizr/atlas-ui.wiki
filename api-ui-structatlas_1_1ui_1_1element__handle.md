# atlas::ui::element_handle

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/e8aeac22e22124d808ff9cfc1e166896bb43f507/libs/ui/include/atlas/ui/commands.hpp#L20)

Owner of session-bound elements and one serial command stream.

Opaque identity; a tree validates its session, slot and generation together.

## Public Attrib

<a name="structatlas_1_1ui_1_1element__handle_1ae540e2a3b30240b5934dc67cf2684fe0"></a>

### `index`

```cpp
std::uint32_t atlas::ui::element_handle::index = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e8aeac22e22124d808ff9cfc1e166896bb43f507/libs/ui/include/atlas/ui/commands.hpp#L22)

Slot zero is usable; generations distinguish reuse.

<a name="structatlas_1_1ui_1_1element__handle_1a62f9c491d4fbe12344b575ae5027a443"></a>

### `generation`

```cpp
std::uint32_t atlas::ui::element_handle::generation = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e8aeac22e22124d808ff9cfc1e166896bb43f507/libs/ui/include/atlas/ui/commands.hpp#L23)

Zero denotes an invalid identity.

<a name="structatlas_1_1ui_1_1element__handle_1a8784d7f2f4490146cb117c5d6dd935be"></a>

### `session`

```cpp
std::uint64_t atlas::ui::element_handle::session = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e8aeac22e22124d808ff9cfc1e166896bb43f507/libs/ui/include/atlas/ui/commands.hpp#L24)

Zero is reserved for standalone, unbound command production.

## Public Func

<a name="structatlas_1_1ui_1_1element__handle_1acfda20289edf60033ce335a63a6f6a70"></a>

### `operator==`

```cpp
bool atlas::ui::element_handle::operator==(const element_handle &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e8aeac22e22124d808ff9cfc1e166896bb43f507/libs/ui/include/atlas/ui/commands.hpp#L25)

Compare complete identities.

