# atlas::scripting::condition_context

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/scripting/include/atlas/scripting/callables.hpp#L87)

A read capability borrowed only during the current synchronous callback.

## Friend

<a name="classatlas_1_1scripting_1_1condition__context_1a8defe5d960aba53ae1455431918029f6"></a>

### `domain`

```cpp
friend class domain
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/scripting/include/atlas/scripting/callables.hpp#L95)

Only the owning registry creates a capability.

<a name="classatlas_1_1scripting_1_1condition__context_1a9019a0bd99113643a5216c27b4fa70e3"></a>

### `detail::lua_vm`

```cpp
friend class detail::lua_vm
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/scripting/include/atlas/scripting/callables.hpp#L96)

Protected Lua calls receive the same scoped capability.

## Protected Attrib

<a name="classatlas_1_1scripting_1_1condition__context_1aa182a4d27f395d66ac9af6dfe5c706ec"></a>

### `scope_`

```cpp
detail::call_scope& atlas::scripting::condition_context::scope_
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/scripting/include/atlas/scripting/callables.hpp#L98)

Never shared with a worker or retained by a descriptor.

## Public Func

<a name="classatlas_1_1scripting_1_1condition__context_1a177dd211fda075557d062755e5158e24"></a>

### `get`

```cpp
mvvm::value atlas::scripting::condition_context::get(std::string_view field) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/scripting/include/atlas/scripting/callables.hpp#L90)

Read committed model state by stable name.

<a name="classatlas_1_1scripting_1_1condition__context_1a2a7574b92b0976f7cbbc1f3b549abcaa"></a>

### `condition_context`

```cpp
atlas::scripting::condition_context::condition_context(const condition_context &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/scripting/include/atlas/scripting/callables.hpp#L91)

Never retain borrowed invocation state.

<a name="classatlas_1_1scripting_1_1condition__context_1a0cce31e158efc172f5ae964abdc352a1"></a>

### `operator=`

```cpp
condition_context & atlas::scripting::condition_context::operator=(const condition_context &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/scripting/include/atlas/scripting/callables.hpp#L93)

Preserve scoped lifetime.

## Protected Func

<a name="classatlas_1_1scripting_1_1condition__context_1a41e5dfb9d2c51ca1461944a672ebf67a"></a>

### `condition_context`

```cpp
atlas::scripting::condition_context::condition_context(detail::call_scope &scope)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/scripting/include/atlas/scripting/callables.hpp#L97)

Borrow one invocation.

