# atlas::ui_mvvm

[Library index](library-ui_mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/ui_mvvm/include/atlas/ui_mvvm/action_handler.hpp#L8)



- [atlas::ui_mvvm::action_binding_definition](api-ui_mvvm-structatlas_1_1ui__mvvm_1_1action__binding__definition)

- [atlas::ui_mvvm::action_handler](api-ui_mvvm-classatlas_1_1ui__mvvm_1_1action__handler)

- [atlas::ui_mvvm::binding_definition](api-ui_mvvm-structatlas_1_1ui__mvvm_1_1binding__definition)

- [atlas::ui_mvvm::binding_handle](api-ui_mvvm-structatlas_1_1ui__mvvm_1_1binding__handle)

- [atlas::ui_mvvm::binding_limits](api-ui_mvvm-structatlas_1_1ui__mvvm_1_1binding__limits)

- [atlas::ui_mvvm::binding_session](api-ui_mvvm-classatlas_1_1ui__mvvm_1_1binding__session)

## Enum

<a name="binding__session_8hpp_1a0fdb84d966e8b52673162ddaaa7a8b61"></a>

### `binding_mode`

```cpp
binding_mode
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/ui_mvvm/include/atlas/ui_mvvm/binding_session.hpp#L12)

Reverse updates are explicit UI event-handler demands, never hidden state polling.

<a name="binding__session_8hpp_1a0fdb84d966e8b52673162ddaaa7a8b61aa78e2b6859393b825bdf8f6a0a9668ad"></a>

#### `one_way`

Model to UI only.

<a name="binding__session_8hpp_1a0fdb84d966e8b52673162ddaaa7a8b61a0fa44359808011f346e62d3f6df437f4"></a>

#### `two_way`

Allow explicit write_back to the model.

