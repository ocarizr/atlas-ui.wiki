# atlas::scripting::domain

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L83)

Independent UI/application lifetime; one interpreter, many isolated behavior contexts.

## Public Func

<a name="classatlas_1_1scripting_1_1domain_1a3e3d76915d34f95799d521d01156a4b0"></a>

### `domain`

```cpp
atlas::scripting::domain::domain(session_limits limits={}, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L86)

Retain bounded shared infrastructure.

<a name="classatlas_1_1scripting_1_1domain_1abbe13473d32d76895c52b6b7717fec6f"></a>

### `~domain`

```cpp
atlas::scripting::domain::~domain()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L89)

Shut down on the coordinator, outside event dispatch.

<a name="classatlas_1_1scripting_1_1domain_1a8940461897382b406f271fdd117fef2e"></a>

### `domain`

```cpp
atlas::scripting::domain::domain(const domain &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L90)

One interpreter owner.

<a name="classatlas_1_1scripting_1_1domain_1ac014c57c257fbf4e54e2086d98f23333"></a>

### `operator=`

```cpp
domain & atlas::scripting::domain::operator=(const domain &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L91)

No shared mutable domain aliases.

<a name="classatlas_1_1scripting_1_1domain_1a94f44eb45b84fa9724903fb5b9d59b1e"></a>

### `bind_context`

```cpp
void atlas::scripting::domain::bind_context(std::string name, std::shared_ptr< mvvm::view_model > model)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L92)

Register before creating dependent instances.

<a name="classatlas_1_1scripting_1_1domain_1adca5f5e5c2190df8e43040627d5a60e4"></a>

### `register_source`

```cpp
void atlas::scripting::domain::register_source(source_asset source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L95)

Admit immutable monotonically versioned bytes.

<a name="classatlas_1_1scripting_1_1domain_1a39231d4634d8929890b0a16fcd98572e"></a>

### `register_service`

```cpp
void atlas::scripting::domain::register_service(service_definition service)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L96)

Register a typed project capability.

<a name="classatlas_1_1scripting_1_1domain_1a654d48c88d989a9d2c45806507cc2378"></a>

### `create`

```cpp
instance_handle atlas::scripting::domain::create(behavior_spec spec)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L98)

Append one isolated instance in registration order.

<a name="classatlas_1_1scripting_1_1domain_1a2de6e7d7b402de4e02da543d4c127d5a"></a>

### `reload`

```cpp
instance_handle atlas::scripting::domain::reload(instance_handle instance)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L99)

Transactional fresh script state; retire old handles/results.

<a name="classatlas_1_1scripting_1_1domain_1a0113ffd32055d0402365c8a8b1b65553"></a>

### `remove`

```cpp
void atlas::scripting::domain::remove(instance_handle instance)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L102)

Retire subscriptions/work and the instance environment.

<a name="classatlas_1_1scripting_1_1domain_1a428d40a443eb3ee12d8024ce7d4ea4f6"></a>

### `set_enabled`

```cpp
void atlas::scripting::domain::set_enabled(instance_handle instance, bool enabled)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L103)

Disable retires subscriptions and pending work.

<a name="classatlas_1_1scripting_1_1domain_1aa51cc3e200bc9b537c2d68d27038e0b4"></a>

### `begin_frame`

```cpp
void atlas::scripting::domain::begin_frame(std::uint64_t frame)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L105)

Models must already have the same healthy frame.

<a name="classatlas_1_1scripting_1_1domain_1a9942d35708cdb784f5afd9975d15d272"></a>

### `call`

```cpp
std::vector< mvvm::value > atlas::scripting::domain::call(instance_handle instance, std::string_view handler, std::span< const mvvm::value > arguments={}, std::span< const mvvm::value_type > result_types={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L107)

Route one generation-checked event through the Lua director.

<a name="classatlas_1_1scripting_1_1domain_1a2e72a727ea7d66ffa44c1f3b027dabea"></a>

### `dispatch`

```cpp
void atlas::scripting::domain::dispatch(std::string_view handler, std::span< const mvvm::value > arguments={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L111)

Visit enabled instances in deterministic registration order.

<a name="classatlas_1_1scripting_1_1domain_1a159c4fd2881c3c600c10e1ef0a9c464c"></a>

### `synchronize`

```cpp
void atlas::scripting::domain::synchronize()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L114)

Apply script listener changes after all model flushes.

<a name="classatlas_1_1scripting_1_1domain_1aa4a3e74306638cdc45e2e6776bace652"></a>

### `take_requests`

```cpp
std::vector< instance_work > atlas::scripting::domain::take_requests()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L116)

Transfer value-only native requests with their owner identity.

<a name="classatlas_1_1scripting_1_1domain_1ae92c98adffe3a903a98ad04e63fa0fac"></a>

### `deliver_results`

```cpp
void atlas::scripting::domain::deliver_results()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L117)

Accept ready per-instance ordered prefixes on the coordinator.

<a name="classatlas_1_1scripting_1_1domain_1a57e8da8dea57147b1cbe70b85e66dc06"></a>

### `enqueue`

```cpp
void atlas::scripting::domain::enqueue(domain_message message)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L118)

Admit owner-thread ingress for the current frame.

<a name="classatlas_1_1scripting_1_1domain_1a0adf7a04c3b683577e649e6dfaa05adc"></a>

### `deliver_messages`

```cpp
void atlas::scripting::domain::deliver_messages()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L119)

Dispatch in sequence order, dropping retired/disabled targets.

<a name="classatlas_1_1scripting_1_1domain_1a88fa3a02d71833dd1f19ad440e188a44"></a>

### `attach_debugger`

```cpp
void atlas::scripting::domain::attach_debugger(instance_handle instance, debugger_options options)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L120)

Debug a selected execution context in this domain.

<a name="classatlas_1_1scripting_1_1domain_1ae847aa8d340f3497616ef7ccb394f312"></a>

### `detach_debugger`

```cpp
void atlas::scripting::domain::detach_debugger(instance_handle instance)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L123)

Retire selected context's development attachment.

<a name="classatlas_1_1scripting_1_1domain_1ab70cdc7139993b4cdab1c05c6e25b1b5"></a>

### `inspect`

```cpp
statistics atlas::scripting::domain::inspect(instance_handle instance) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L126)

Observe one validated execution context.

<a name="classatlas_1_1scripting_1_1domain_1a89700418bbf546a131a2a5058ca47f52"></a>

### `inspect`

```cpp
domain_statistics atlas::scripting::domain::inspect() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L127)

Observe aggregate interpreter usage.

<a name="classatlas_1_1scripting_1_1domain_1a11fe7d0f3f128cb9c2ca56383d39d7e0"></a>

### `shutdown`

```cpp
void atlas::scripting::domain::shutdown()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/scripting/include/atlas/scripting/domain.hpp#L128)

Idempotently cancel instances; independent domains remain active.

