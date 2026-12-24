# atlas::scripting::domain

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L94)

Independent UI/application lifetime; one interpreter, many isolated behavior contexts.

## Public Func

<a name="classatlas_1_1scripting_1_1domain_1a028c2a5ab0bb6e1320a97795709c3e53"></a>

### `domain`

```cpp
atlas::scripting::domain::domain(session_limits limits={}, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services destinations={}, script_diagnostics_options script_diagnostics={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L97)

Retain bounded infrastructure.

<a name="classatlas_1_1scripting_1_1domain_1abbe13473d32d76895c52b6b7717fec6f"></a>

### `~domain`

```cpp
atlas::scripting::domain::~domain()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L101)

Shut down on the coordinator, outside event dispatch.

<a name="classatlas_1_1scripting_1_1domain_1a8940461897382b406f271fdd117fef2e"></a>

### `domain`

```cpp
atlas::scripting::domain::domain(const domain &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L102)

One interpreter owner.

<a name="classatlas_1_1scripting_1_1domain_1ac014c57c257fbf4e54e2086d98f23333"></a>

### `operator=`

```cpp
domain & atlas::scripting::domain::operator=(const domain &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L103)

No shared mutable domain aliases.

<a name="classatlas_1_1scripting_1_1domain_1a94f44eb45b84fa9724903fb5b9d59b1e"></a>

### `bind_context`

```cpp
void atlas::scripting::domain::bind_context(std::string name, std::shared_ptr< mvvm::view_model > model)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L104)

Register before creating dependent instances.

<a name="classatlas_1_1scripting_1_1domain_1aa5542d8f9b29a3764c4b9e798378c994"></a>

### `release_context`

```cpp
void atlas::scripting::domain::release_context(std::string_view name)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L109)

Retire this context's behaviors/work and model ownership without callbacks; idempotent after shutdown.

<a name="classatlas_1_1scripting_1_1domain_1adca5f5e5c2190df8e43040627d5a60e4"></a>

### `register_source`

```cpp
void atlas::scripting::domain::register_source(source_asset source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L110)

Admit immutable monotonically versioned bytes.

<a name="classatlas_1_1scripting_1_1domain_1a39231d4634d8929890b0a16fcd98572e"></a>

### `register_service`

```cpp
void atlas::scripting::domain::register_service(service_definition service)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L111)

Register a typed project capability.

<a name="classatlas_1_1scripting_1_1domain_1ac1923f65bd1fbe6f196bd9978355bda6"></a>

### `register_action`

```cpp
void atlas::scripting::domain::register_action(callable_origin origin, callable_descriptor descriptor, native_action action)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L113)

Register a bounded native producer; duplicate IDs never override another origin.

<a name="classatlas_1_1scripting_1_1domain_1a3f9e87b1d42dd50ed188fafbe40c5a50"></a>

### `register_condition`

```cpp
void atlas::scripting::domain::register_condition(callable_origin origin, callable_descriptor descriptor, native_condition condition)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L116)

Register a bounded native predicate with only a read capability.

<a name="classatlas_1_1scripting_1_1domain_1af094a64cbd8fef7c8da3f4f246769735"></a>

### `load_callable_module`

```cpp
void atlas::scripting::domain::load_callable_module(callable_module module)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L119)

Discover/replace a module atomically from registered immutable source snapshots.

<a name="classatlas_1_1scripting_1_1domain_1aa14cfb633498195c93d87970789b223d"></a>

### `remove_callable`

```cpp
void atlas::scripting::domain::remove_callable(std::string_view id)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L121)

Retire a registration and invalidate its bound work without reusing its generation.

<a name="classatlas_1_1scripting_1_1domain_1a5c664be4c09ff7c3a97c413b5184615a"></a>

### `callable_descriptors`

```cpp
std::vector< callable_descriptor > atlas::scripting::domain::callable_descriptors() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L123)

Copy bounded inspector metadata; discovery does not execute registered functions.

<a name="classatlas_1_1scripting_1_1domain_1a5413e6048d870423291dc1a1d3c6c916"></a>

### `bind_callable`

```cpp
callable_binding atlas::scripting::domain::bind_callable(std::string_view id, std::string_view context)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L125)

Resolve names once; execution uses exact registration/context generation tokens.

<a name="classatlas_1_1scripting_1_1domain_1abc8961f33ec1dd6081cf1ad21fdc1237"></a>

### `callable_current`

```cpp
bool atlas::scripting::domain::callable_current(callable_binding binding) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L127)

Owner-only validity check.

<a name="classatlas_1_1scripting_1_1domain_1a08cc261c826f37811bd1a0a7fdce9e26"></a>

### `invoke_action`

```cpp
void atlas::scripting::domain::invoke_action(callable_binding binding, std::span< const mvvm::value > arguments={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L128)

Stage then admit.

<a name="classatlas_1_1scripting_1_1domain_1acb5a622440daddf71e8e96744840cb1f"></a>

### `evaluate_condition`

```cpp
bool atlas::scripting::domain::evaluate_condition(callable_binding binding, std::span< const mvvm::value > arguments={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L131)

Exact boolean or throw.

<a name="classatlas_1_1scripting_1_1domain_1a08f1b2f15428d5564052b6ce9c992d72"></a>

### `evaluate_conditions`

```cpp
condition_evaluation atlas::scripting::domain::evaluate_conditions(const condition_node &expression)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L134)

Fail-closed bounded AND/NOT.

<a name="classatlas_1_1scripting_1_1domain_1ad565c24c15776167f8bf0a0c56cec153"></a>

### `take_callable_requests`

```cpp
std::vector< callable_work > atlas::scripting::domain::take_callable_requests()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L136)

Transfer ready owned work descriptions.

<a name="classatlas_1_1scripting_1_1domain_1a8bfe7b5a4171b90d327dcbc79df85942"></a>

### `take_callable_results`

```cpp
std::vector< callable_result > atlas::scripting::domain::take_callable_results()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L138)

Drain ready deterministic prefixes.

<a name="classatlas_1_1scripting_1_1domain_1a654d48c88d989a9d2c45806507cc2378"></a>

### `create`

```cpp
instance_handle atlas::scripting::domain::create(behavior_spec spec)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L140)

Append one isolated instance in registration order.

<a name="classatlas_1_1scripting_1_1domain_1a4d2f2bf2720e52780107a7d96441c301"></a>

### `try_create`

```cpp
script_result< instance_handle > atlas::scripting::domain::try_create(const behavior_spec &spec) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L142)

Prepare and publish a new behavior only after successful initialization.

<a name="classatlas_1_1scripting_1_1domain_1a2de6e7d7b402de4e02da543d4c127d5a"></a>

### `reload`

```cpp
instance_handle atlas::scripting::domain::reload(instance_handle instance)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L143)

Transactional fresh script state; retire old handles/results.

<a name="classatlas_1_1scripting_1_1domain_1adeefcd8048a1832fb7c04a1d1237c540"></a>

### `try_reload`

```cpp
script_result< instance_handle > atlas::scripting::domain::try_reload(instance_handle instance) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L146)

Return the new handle only after successful replacement.

<a name="classatlas_1_1scripting_1_1domain_1a0113ffd32055d0402365c8a8b1b65553"></a>

### `remove`

```cpp
void atlas::scripting::domain::remove(instance_handle instance)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L148)

Retire subscriptions/work and the instance environment.

<a name="classatlas_1_1scripting_1_1domain_1a428d40a443eb3ee12d8024ce7d4ea4f6"></a>

### `set_enabled`

```cpp
void atlas::scripting::domain::set_enabled(instance_handle instance, bool enabled)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L149)

Disable retires subscriptions and pending work.

<a name="classatlas_1_1scripting_1_1domain_1aa51cc3e200bc9b537c2d68d27038e0b4"></a>

### `begin_frame`

```cpp
void atlas::scripting::domain::begin_frame(std::uint64_t frame)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L151)

Models must already have the same healthy frame.

<a name="classatlas_1_1scripting_1_1domain_1a71b495d572035f88651f197d77cfe152"></a>

### `call`

```cpp
std::vector< mvvm::value > atlas::scripting::domain::call(instance_handle instance, std::string_view handler, std::span< const mvvm::value > arguments={}, std::span< const mvvm::value_type > result_types={}, const result_validator &validate={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L153)

Route one generation-checked event through the Lua director.

<a name="classatlas_1_1scripting_1_1domain_1a31771c297928512697463e8b54155cbf"></a>

### `try_call`

```cpp
script_result< std::vector< mvvm::value > > atlas::scripting::domain::try_call(instance_handle instance, std::string_view handler, std::span< const mvvm::value > arguments={}, std::span< const mvvm::value_type > result_types={}, const result_validator &validate={}) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L160)

Preserve VM, hook and service causes through the owner admission boundary.

<a name="classatlas_1_1scripting_1_1domain_1a2e72a727ea7d66ffa44c1f3b027dabea"></a>

### `dispatch`

```cpp
void atlas::scripting::domain::dispatch(std::string_view handler, std::span< const mvvm::value > arguments={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L164)

Visit enabled instances in deterministic registration order.

<a name="classatlas_1_1scripting_1_1domain_1a159c4fd2881c3c600c10e1ef0a9c464c"></a>

### `synchronize`

```cpp
void atlas::scripting::domain::synchronize()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L167)

Apply script listener changes after all model flushes.

<a name="classatlas_1_1scripting_1_1domain_1aa4a3e74306638cdc45e2e6776bace652"></a>

### `take_requests`

```cpp
std::vector< instance_work > atlas::scripting::domain::take_requests()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L169)

Transfer value-only native requests with their owner identity.

<a name="classatlas_1_1scripting_1_1domain_1ae92c98adffe3a903a98ad04e63fa0fac"></a>

### `deliver_results`

```cpp
void atlas::scripting::domain::deliver_results()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L170)

Accept ready per-instance ordered prefixes on the coordinator.

<a name="classatlas_1_1scripting_1_1domain_1a57e8da8dea57147b1cbe70b85e66dc06"></a>

### `enqueue`

```cpp
void atlas::scripting::domain::enqueue(domain_message message)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L171)

Admit owner-thread ingress for the current frame.

<a name="classatlas_1_1scripting_1_1domain_1a0adf7a04c3b683577e649e6dfaa05adc"></a>

### `deliver_messages`

```cpp
void atlas::scripting::domain::deliver_messages()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L172)

Dispatch in sequence order, dropping retired/disabled targets.

<a name="classatlas_1_1scripting_1_1domain_1ab16a4ed21766d5f533e0b33cf865fe25"></a>

### `try_deliver_messages`

```cpp
script_result< void > atlas::scripting::domain::try_deliver_messages() noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L174)

Consume a failed message once and leave the unattempted suffix queued.

<a name="classatlas_1_1scripting_1_1domain_1a88fa3a02d71833dd1f19ad440e188a44"></a>

### `attach_debugger`

```cpp
void atlas::scripting::domain::attach_debugger(instance_handle instance, debugger_options options)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L175)

Debug a selected execution context in this domain.

<a name="classatlas_1_1scripting_1_1domain_1ae847aa8d340f3497616ef7ccb394f312"></a>

### `detach_debugger`

```cpp
void atlas::scripting::domain::detach_debugger(instance_handle instance)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L178)

Retire selected context's development attachment.

<a name="classatlas_1_1scripting_1_1domain_1ab70cdc7139993b4cdab1c05c6e25b1b5"></a>

### `inspect`

```cpp
statistics atlas::scripting::domain::inspect(instance_handle instance) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L181)

Observe one validated execution context.

<a name="classatlas_1_1scripting_1_1domain_1a89700418bbf546a131a2a5058ca47f52"></a>

### `inspect`

```cpp
domain_statistics atlas::scripting::domain::inspect() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L182)

Observe aggregate interpreter usage.

<a name="classatlas_1_1scripting_1_1domain_1a11fe7d0f3f128cb9c2ca56383d39d7e0"></a>

### `shutdown`

```cpp
void atlas::scripting::domain::shutdown()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/domain.hpp#L183)

Idempotently cancel instances; independent domains remain active.

