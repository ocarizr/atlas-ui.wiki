# atlas::ui::element_handle

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/439078cf7ee38f5eef9d550efa79d24ab9235da5/libs/ui/include/atlas/ui/commands.hpp#L18)

Session-local opaque identity; the future tree validates generation/liveness.

## Public Attrib

<a name="structatlas_1_1ui_1_1element__handle_1ae540e2a3b30240b5934dc67cf2684fe0"></a>

### `index`

```cpp
std::uint32_t atlas::ui::element_handle::index = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/439078cf7ee38f5eef9d550efa79d24ab9235da5/libs/ui/include/atlas/ui/commands.hpp#L20)

Slot zero is usable; generations distinguish reuse.

<a name="structatlas_1_1ui_1_1element__handle_1a62f9c491d4fbe12344b575ae5027a443"></a>

### `generation`

```cpp
std::uint32_t atlas::ui::element_handle::generation = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/439078cf7ee38f5eef9d550efa79d24ab9235da5/libs/ui/include/atlas/ui/commands.hpp#L21)

Zero denotes an invalid identity.

## Public Func

<a name="structatlas_1_1ui_1_1element__handle_1acfda20289edf60033ce335a63a6f6a70"></a>

### `operator==`

```cpp
bool atlas::ui::element_handle::operator==(const element_handle &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/439078cf7ee38f5eef9d550efa79d24ab9235da5/libs/ui/include/atlas/ui/commands.hpp#L22)

Compare complete identities.

