# atlas::scripting::session

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/scripting/include/atlas/scripting/session.hpp#L102)

One logical Lua behavior/model; a domain can share its physical interpreter.

## Public Func

<a name="classatlas_1_1scripting_1_1session_1a40a0e7e3309482d4a32958929358de59"></a>

### `session`

```cpp
atlas::scripting::session::session(std::shared_ptr< mvvm::view_model > model, session_limits limits={}, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services destinations={}, script_diagnostics_options script_diagnostics={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/scripting/include/atlas/scripting/session.hpp#L105)

Retain infrastructure.

<a name="classatlas_1_1scripting_1_1session_1ac645a292105521b5447b0e4e8f8150af"></a>

### `~session`

```cpp
atlas::scripting::session::~session()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/scripting/include/atlas/scripting/session.hpp#L110)

Cancel transport and release observers/VM on the owner, outside callbacks.

<a name="classatlas_1_1scripting_1_1session_1aad1669d29dc3f18f72badca710eb6fb9"></a>

### `session`

```cpp
atlas::scripting::session::session(const session &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/scripting/include/atlas/scripting/session.hpp#L111)

A Lua stack has one execution owner.

<a name="classatlas_1_1scripting_1_1session_1a3a7f41d2b9eb3c8ed295e31302f2398f"></a>

### `operator=`

```cpp
session & atlas::scripting::session::operator=(const session &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/scripting/include/atlas/scripting/session.hpp#L112)

No mutable VM aliases.

<a name="classatlas_1_1scripting_1_1session_1aece818a8968414bab36cb8b213086265"></a>

### `load`

```cpp
void atlas::scripting::session::load(std::string_view source, std::string_view source_name="behavior")
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/scripting/include/atlas/scripting/session.hpp#L113)

Named text load.

<a name="classatlas_1_1scripting_1_1session_1a57534b62714dc2dbf418864de53fc1b6"></a>

### `try_load`

```cpp
script_result< void > atlas::scripting::session::try_load(std::string_view source, std::string_view source_name="behavior") noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/scripting/include/atlas/scripting/session.hpp#L116)

On failure the previous generation retains all work and subscriptions.

<a name="classatlas_1_1scripting_1_1session_1a08803b358e70a536d544f69050ab1926"></a>

### `attach_debugger`

```cpp
void atlas::scripting::session::attach_debugger(debugger_options options)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/scripting/include/atlas/scripting/session.hpp#L120)

Attach after load, outside frame callbacks.

<a name="classatlas_1_1scripting_1_1session_1abbb5ac2d6e32b6a104b4080e663c2372"></a>

### `detach_debugger`

```cpp
void atlas::scripting::session::detach_debugger()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/scripting/include/atlas/scripting/session.hpp#L121)

Disconnect without exposing debug APIs to application scripts.

<a name="classatlas_1_1scripting_1_1session_1ac742b95acd0aca8438ba17e711a3a782"></a>

### `begin_frame`

```cpp
void atlas::scripting::session::begin_frame(std::uint64_t frame)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/scripting/include/atlas/scripting/session.hpp#L122)

Require the matching healthy model frame.

<a name="classatlas_1_1scripting_1_1session_1afb22a92e21b10cd69eaa1ba5fa84eae3"></a>

### `call`

```cpp
std::vector< mvvm::value > atlas::scripting::session::call(std::string_view handler, std::span< const mvvm::value > arguments={}, std::span< const mvvm::value_type > result_types={}, const result_validator &validate={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/scripting/include/atlas/scripting/session.hpp#L124)

Run an optional named handler and admit its demands only after successful return.

<a name="classatlas_1_1scripting_1_1session_1a759c3c47564dd91c9786c79eb326d262"></a>

### `try_call`

```cpp
script_result< std::vector< mvvm::value > > atlas::scripting::session::try_call(std::string_view handler, std::span< const mvvm::value > arguments={}, std::span< const mvvm::value_type > result_types={}, const result_validator &validate={}) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/scripting/include/atlas/scripting/session.hpp#L130)

Run a producer with typed failure reporting and the same admission rules.

<a name="classatlas_1_1scripting_1_1session_1a84ce75b8dcecb839a9746debcd0d691a"></a>

### `watch`

```cpp
std::uint64_t atlas::scripting::session::watch(mvvm::field_handle field, std::string_view handler)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/scripting/include/atlas/scripting/session.hpp#L133)

Compile observer.

<a name="classatlas_1_1scripting_1_1session_1abf9d5d8884b0ae02a128dc53efb517a1"></a>

### `watch`

```cpp
std::uint64_t atlas::scripting::session::watch(mvvm::action_handle action, std::string_view handler)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/scripting/include/atlas/scripting/session.hpp#L134)

Compile observer.

<a name="classatlas_1_1scripting_1_1session_1aa6569824630d78b25c4a92ac68703b03"></a>

### `watch`

```cpp
std::uint64_t atlas::scripting::session::watch(mvvm::event_handle event, std::string_view handler)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/scripting/include/atlas/scripting/session.hpp#L136)

Compile observer.

<a name="classatlas_1_1scripting_1_1session_1aa23dfb8e76ab2fcdbfc945429ccd0303"></a>

### `unwatch`

```cpp
void atlas::scripting::session::unwatch(std::uint64_t token)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/scripting/include/atlas/scripting/session.hpp#L137)

Idempotent owner cleanup, including during callbacks.

<a name="classatlas_1_1scripting_1_1session_1af148a3205ea3b814f7fb096afbb7277c"></a>

### `synchronize`

```cpp
void atlas::scripting::session::synchronize()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/scripting/include/atlas/scripting/session.hpp#L138)

Apply script-created listener edits outside model flushes.

<a name="classatlas_1_1scripting_1_1session_1a41e343c50c30f0c9d81cf85fcd868288"></a>

### `take_requests`

```cpp
std::vector< work_request > atlas::scripting::session::take_requests()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/scripting/include/atlas/scripting/session.hpp#L139)

Transfer unissued native work at owner boundary.

<a name="classatlas_1_1scripting_1_1session_1a04a85bbefddcd5d1b41838b5e4779482"></a>

### `deliver_results`

```cpp
void atlas::scripting::session::deliver_results()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/scripting/include/atlas/scripting/session.hpp#L140)

Deliver ready submission-order prefix to optional on_result.

<a name="classatlas_1_1scripting_1_1session_1ae92e262eaa363983ae1cf0c1942ac03f"></a>

### `shutdown`

```cpp
void atlas::scripting::session::shutdown()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/scripting/include/atlas/scripting/session.hpp#L141)

Idempotent cancellation; no script execution or worker join.

<a name="classatlas_1_1scripting_1_1session_1ac0c93ab93fbc3fc4319c93a21ddd04ed"></a>

### `inspect`

```cpp
statistics atlas::scripting::session::inspect() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/scripting/include/atlas/scripting/session.hpp#L142)

Owner-only observations.

## Public Static Func

<a name="classatlas_1_1scripting_1_1session_1aff46ed45e0e39eb0e1999da4fc5477d5"></a>

### `debugger_available`

```cpp
static bool atlas::scripting::session::debugger_available() noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/scripting/include/atlas/scripting/session.hpp#L119)

Compiled development capability; false in shipping.

