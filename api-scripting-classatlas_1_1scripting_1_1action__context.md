# atlas::scripting::action_context

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/scripting/include/atlas/scripting/callables.hpp#L102)

Actions stage complete demands and publish only after successful callback return.

- [atlas::scripting::condition_context](api-scripting-classatlas_1_1scripting_1_1condition__context)

## Friend

<a name="classatlas_1_1scripting_1_1action__context_1a9019a0bd99113643a5216c27b4fa70e3"></a>

### `detail::lua_vm`

```cpp
friend class detail::lua_vm
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/scripting/include/atlas/scripting/callables.hpp#L114)

Protected Lua calls stage through the same transaction.

## Public Func

<a name="classatlas_1_1scripting_1_1action__context_1a7f76d52e9ff664ac685b00e45b852d2b"></a>

### `set`

```cpp
void atlas::scripting::action_context::set(std::string_view field, mvvm::value value)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/scripting/include/atlas/scripting/callables.hpp#L105)

Queue an exact typed field assignment.

<a name="classatlas_1_1scripting_1_1action__context_1a7e0d722f4ab4a6e52cdb6e846b51c6ed"></a>

### `invoke`

```cpp
void atlas::scripting::action_context::invoke(std::string_view action, std::span< const mvvm::value > arguments={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/scripting/include/atlas/scripting/callables.hpp#L106)

Queue a model action.

<a name="classatlas_1_1scripting_1_1action__context_1abf2c578cd32aef4739e5c7b2ba0f3a90"></a>

### `emit`

```cpp
void atlas::scripting::action_context::emit(std::string_view event, std::span< const mvvm::value > arguments={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/scripting/include/atlas/scripting/callables.hpp#L108)

Queue a model event.

<a name="classatlas_1_1scripting_1_1action__context_1a7fa6f1396cfd905fbf472d67186d5140"></a>

### `request`

```cpp
void atlas::scripting::action_context::request(std::string_view operation, std::span< const mvvm::value > arguments={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/scripting/include/atlas/scripting/callables.hpp#L110)

Queue owned native work.

