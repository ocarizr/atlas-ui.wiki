# atlas::scripting

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/scripting/include/atlas/scripting/callables.hpp#L9)



- [atlas::scripting::action_context](api-scripting-classatlas_1_1scripting_1_1action__context)

- [atlas::scripting::behavior_spec](api-scripting-structatlas_1_1scripting_1_1behavior__spec)

- [atlas::scripting::callable_binding](api-scripting-structatlas_1_1scripting_1_1callable__binding)

- [atlas::scripting::callable_choice](api-scripting-structatlas_1_1scripting_1_1callable__choice)

- [atlas::scripting::callable_descriptor](api-scripting-structatlas_1_1scripting_1_1callable__descriptor)

- [atlas::scripting::callable_module](api-scripting-structatlas_1_1scripting_1_1callable__module)

- [atlas::scripting::callable_origin](api-scripting-structatlas_1_1scripting_1_1callable__origin)

- [atlas::scripting::callable_parameter](api-scripting-structatlas_1_1scripting_1_1callable__parameter)

- [atlas::scripting::callable_result](api-scripting-structatlas_1_1scripting_1_1callable__result)

- [atlas::scripting::callable_work](api-scripting-structatlas_1_1scripting_1_1callable__work)

- [atlas::scripting::condition_context](api-scripting-classatlas_1_1scripting_1_1condition__context)

- [atlas::scripting::condition_evaluation](api-scripting-structatlas_1_1scripting_1_1condition__evaluation)

- [atlas::scripting::condition_node](api-scripting-structatlas_1_1scripting_1_1condition__node)

- [atlas::scripting::debug_message](api-scripting-structatlas_1_1scripting_1_1debug__message)

- [atlas::scripting::debug_transport](api-scripting-classatlas_1_1scripting_1_1debug__transport)

- [atlas::scripting::debugger_options](api-scripting-structatlas_1_1scripting_1_1debugger__options)

- [atlas::scripting::domain](api-scripting-classatlas_1_1scripting_1_1domain)

- [atlas::scripting::domain_message](api-scripting-structatlas_1_1scripting_1_1domain__message)

- [atlas::scripting::domain_statistics](api-scripting-structatlas_1_1scripting_1_1domain__statistics)

- [atlas::scripting::event_route](api-scripting-structatlas_1_1scripting_1_1event__route)

- [atlas::scripting::instance_handle](api-scripting-structatlas_1_1scripting_1_1instance__handle)

- [atlas::scripting::instance_work](api-scripting-structatlas_1_1scripting_1_1instance__work)

- [atlas::scripting::script_diagnostics_options](api-scripting-structatlas_1_1scripting_1_1script__diagnostics__options)

- [atlas::scripting::service_definition](api-scripting-structatlas_1_1scripting_1_1service__definition)

- [atlas::scripting::session](api-scripting-classatlas_1_1scripting_1_1session)

- [atlas::scripting::session_limits](api-scripting-structatlas_1_1scripting_1_1session__limits)

- [atlas::scripting::source_asset](api-scripting-structatlas_1_1scripting_1_1source__asset)

- [atlas::scripting::statistics](api-scripting-structatlas_1_1scripting_1_1statistics)

- [atlas::scripting::synchronous_service](api-scripting-classatlas_1_1scripting_1_1synchronous__service)

- [atlas::scripting::work_request](api-scripting-classatlas_1_1scripting_1_1work__request)

## Enum

<a name="callables_8hpp_1a59182016d35e65bc32681516a1c99554"></a>

### `callable_origin_kind`

```cpp
callable_origin_kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/scripting/include/atlas/scripting/callables.hpp#L19)

Registry and interpreter owner.

Scope metadata never grants authority to replace another origin's registrations.

<a name="callables_8hpp_1a59182016d35e65bc32681516a1c99554aad1943a9fd6d3d7ee1e6af41a5b0d3e7"></a>

#### `engine`

Built-in tooling contribution.

<a name="callables_8hpp_1a59182016d35e65bc32681516a1c99554a46f86faa6bbf9ac94a7e459509a20ed0"></a>

#### `project`

Project-owned category.

<a name="callables_8hpp_1a59182016d35e65bc32681516a1c99554ac3e180bff05652378736e5fef197a3d0"></a>

#### `add_on`

Optional extension contribution.

<a name="callables_8hpp_1a62068430a2e9e6b800b32b40e77534a2"></a>

### `callable_kind`

```cpp
callable_kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/scripting/include/atlas/scripting/callables.hpp#L34)

Registered actions produce demands; conditions return exactly one boolean.

<a name="callables_8hpp_1a62068430a2e9e6b800b32b40e77534a2a418c5509e2171d55b0aee5c2ea4442b5"></a>

#### `action`

Deferred demand producer.

<a name="callables_8hpp_1a62068430a2e9e6b800b32b40e77534a2a3f9178c25b78ed8bed19091bcb62e266"></a>

#### `condition`

Read-only boolean predicate.

<a name="callables_8hpp_1a35fc07cf1e351cf56a0317833d01774b"></a>

### `condition_status`

```cpp
condition_status
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/scripting/include/atlas/scripting/callables.hpp#L132)

Invalid bindings and execution failures remain distinct from a legitimate false result.

<a name="callables_8hpp_1a35fc07cf1e351cf56a0317833d01774ba9849f97a8c5546c9906a059d1dd3ec64"></a>

#### `passed`

Successfully granted permission.

<a name="callables_8hpp_1a35fc07cf1e351cf56a0317833d01774ba61326117ed4a9ddf3f754e71e119e5b3"></a>

#### `blocked`

Successfully denied permission.

<a name="callables_8hpp_1a35fc07cf1e351cf56a0317833d01774bafedb2d84cafe20862cb4399751a8a7e3"></a>

#### `invalid`

Unresolved or malformed expression.

<a name="callables_8hpp_1a35fc07cf1e351cf56a0317833d01774ba26934eb377001f66e37289a5c93fe284"></a>

#### `failed`

Implementation or execution-budget failure.

## Typedef

<a name="callables_8hpp_1adc61b80023c4cd8bad100a47aad7574f"></a>

### `native_action`

```cpp
using atlas::scripting::native_action = std::function<void(
   action_context&, std::span<const mvvm::value>)>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/scripting/include/atlas/scripting/callables.hpp#L118)

Cooperative bounded producer.

<a name="callables_8hpp_1ad4967829e7f6640ac82d1006bcc0b3e3"></a>

### `native_condition`

```cpp
using atlas::scripting::native_condition = std::function<bool(
   const condition_context&, std::span<const mvvm::value>)>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/scripting/include/atlas/scripting/callables.hpp#L120)

Read-only predicate.

<a name="session_8hpp_1a7b2000a6715f54df8cec282d02eff19d"></a>

### `result_validator`

```cpp
using atlas::scripting::result_validator = std::function<void(std::span<const mvvm::value>)>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/scripting/include/atlas/scripting/session.hpp#L16)

Validate returned protocol values before any script demands are admitted; throw to reject.

## Func

<a name="callables_8hpp_1a198a5ba0ee5487f40ac2732dde8e8470"></a>

### `generate_callable_category`

```cpp
std::string atlas::scripting::generate_callable_category(std::span< const callable_descriptor > definitions)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/scripting/include/atlas/scripting/callables.hpp#L171)

Generate a category module with typed descriptors and contributor annotations.

<a name="callables_8hpp_1a24ef0eb4528db4f8e5af035cd970efbc"></a>

### `generate_callable_entrypoint`

```cpp
std::string atlas::scripting::generate_callable_entrypoint(std::span< const std::string > sources)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/scripting/include/atlas/scripting/callables.hpp#L173)

Generate a deterministic entrypoint importing registered catalog source identities.

<a name="session_8hpp_1a92344a38b7389178d50ff2dc5b0bf7a8"></a>

### `declared_event_handlers`

```cpp
std::vector< std::string > atlas::scripting::declared_event_handlers(std::string_view source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/scripting/include/atlas/scripting/session.hpp#L19)

Compile Lua without running it and read leading `---@atlas-handler` declarations.

