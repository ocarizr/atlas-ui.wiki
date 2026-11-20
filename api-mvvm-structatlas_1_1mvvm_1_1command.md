# atlas::mvvm::command

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/d0ee4fa20435f04e358aeb7a179a10f42f245312/libs/mvvm/include/atlas/mvvm/view_model.hpp#L36)

Owned typed command for transactional producer admission, never immediate publication.

## Public Attrib

<a name="structatlas_1_1mvvm_1_1command_1acd953e1a439dd0ca1af3903508571600"></a>

### `target`

```cpp
std::variant<field_handle, action_handle, event_handle> atlas::mvvm::command::target
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d0ee4fa20435f04e358aeb7a179a10f42f245312/libs/mvvm/include/atlas/mvvm/view_model.hpp#L38)

Validated schema slot.

<a name="structatlas_1_1mvvm_1_1command_1a12426a3bb40c1fc4014056bf98eea2b3"></a>

### `update`

```cpp
update_kind atlas::mvvm::command::update = update_kind::assign
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d0ee4fa20435f04e358aeb7a179a10f42f245312/libs/mvvm/include/atlas/mvvm/view_model.hpp#L39)

Relative updates require a numeric field.

<a name="structatlas_1_1mvvm_1_1command_1a827a21a9379ace3f5aafb51a4251ec4a"></a>

### `arguments`

```cpp
std::vector<value> atlas::mvvm::command::arguments
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d0ee4fa20435f04e358aeb7a179a10f42f245312/libs/mvvm/include/atlas/mvvm/view_model.hpp#L40)

One field value or exact signal protocol.

