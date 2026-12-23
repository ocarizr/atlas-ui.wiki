# atlas::ui_mvvm

[Library index](library-ui_mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui_mvvm/include/atlas/ui_mvvm/action_handler.hpp#L8)



- [atlas::ui_mvvm::action_binding_definition](api-ui_mvvm-structatlas_1_1ui__mvvm_1_1action__binding__definition)

- [atlas::ui_mvvm::action_handler](api-ui_mvvm-classatlas_1_1ui__mvvm_1_1action__handler)

- [atlas::ui_mvvm::binding_definition](api-ui_mvvm-structatlas_1_1ui__mvvm_1_1binding__definition)

- [atlas::ui_mvvm::binding_handle](api-ui_mvvm-structatlas_1_1ui__mvvm_1_1binding__handle)

- [atlas::ui_mvvm::binding_limits](api-ui_mvvm-structatlas_1_1ui__mvvm_1_1binding__limits)

- [atlas::ui_mvvm::binding_session](api-ui_mvvm-classatlas_1_1ui__mvvm_1_1binding__session)

- [atlas::ui_mvvm::item_binding](api-ui_mvvm-classatlas_1_1ui__mvvm_1_1item__binding)

## Enum

<a name="binding__session_8hpp_1a0fdb84d966e8b52673162ddaaa7a8b61"></a>

### `binding_mode`

```cpp
binding_mode
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui_mvvm/include/atlas/ui_mvvm/binding_session.hpp#L12)

Reverse updates are explicit UI event-handler demands, never hidden state polling.

<a name="binding__session_8hpp_1a0fdb84d966e8b52673162ddaaa7a8b61aa78e2b6859393b825bdf8f6a0a9668ad"></a>

#### `one_way`

Model to UI only.

<a name="binding__session_8hpp_1a0fdb84d966e8b52673162ddaaa7a8b61a0fa44359808011f346e62d3f6df437f4"></a>

#### `two_way`

Allow explicit write_back to the model.

## Func

<a name="item__binding_8hpp_1aa6efb03a2c2be809f00325a1b849f6b9"></a>

### `convert_property`

```cpp
ui::property_value atlas::ui_mvvm::convert_property(const mvvm::value &value, ui::property property)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui_mvvm/include/atlas/ui_mvvm/item_binding.hpp#L12)

Convert a captured scalar to the same checked UI property domain as ordinary bindings.

<a name="item__binding_8hpp_1a25d6ad8e325c68d28da41ea0c0184fc6"></a>

### `convert_value`

```cpp
mvvm::value atlas::ui_mvvm::convert_value(ui::property_value value, mvvm::value_type type, ui::property property)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui_mvvm/include/atlas/ui_mvvm/item_binding.hpp#L14)

Convert an explicit reverse demand without silent type coercion or integer truncation.

