# atlas::input::input_system

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/input/include/atlas/input/input_system.hpp#L123)

Reusable owner-affine action mapper with explicit capacity and recovery boundaries.

## Public Func

<a name="classatlas_1_1input_1_1input__system_1a0830b872d0d45acd85c23c50e1c51903"></a>

### `input_system`

```cpp
atlas::input::input_system::input_system(input_limits limits={}, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/input/include/atlas/input/input_system.hpp#L126)

No window, worker or SDK owner.

<a name="classatlas_1_1input_1_1input__system_1aeab27a71066e7caeae572c226bc450c8"></a>

### `~input_system`

```cpp
atlas::input::input_system::~input_system()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/input/include/atlas/input/input_system.hpp#L129)

Destroy on owner outside dispatch; no implicit callbacks.

<a name="classatlas_1_1input_1_1input__system_1a39ccfcdfb4e93cf3eb9fac56b2b9592c"></a>

### `input_system`

```cpp
atlas::input::input_system::input_system(const input_system &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/input/include/atlas/input/input_system.hpp#L130)

Unique mutable mapping/state owner.

<a name="classatlas_1_1input_1_1input__system_1aaecae237a4259501e960153bb9aaba6b"></a>

### `operator=`

```cpp
input_system & atlas::input::input_system::operator=(const input_system &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/input/include/atlas/input/input_system.hpp#L131)

No shared mutable facade.

<a name="classatlas_1_1input_1_1input__system_1a04c0aaf5abe43ae76da9951e383749f9"></a>

### `define_action`

```cpp
void atlas::input::input_system::define_action(const action_definition &action)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/input/include/atlas/input/input_system.hpp#L132)

Checked unique action admission.

<a name="classatlas_1_1input_1_1input__system_1aa6587c38bb7dfcf05253585bbfd0a4dc"></a>

### `define_context`

```cpp
void atlas::input::input_system::define_context(const context_definition &context)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/input/include/atlas/input/input_system.hpp#L133)

Checked copied bindings.

<a name="classatlas_1_1input_1_1input__system_1a63aa39a2d94e011130a4d02a5f13a260"></a>

### `rebind`

```cpp
void atlas::input::input_system::rebind(context_id context, std::span< const binding > bindings)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/input/include/atlas/input/input_system.hpp#L134)

Replace at next dispatch.

<a name="classatlas_1_1input_1_1input__system_1a3f5508d3c6201335865edb28b53e401e"></a>

### `request_context`

```cpp
void atlas::input::input_system::request_context(context_id context, bool enabled)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/input/include/atlas/input/input_system.hpp#L136)

Deferred bounded request; allowed in action callbacks.

<a name="classatlas_1_1input_1_1input__system_1a1a6fdb11a6b08098ccf9ae741fdd7795"></a>

### `dispatch`

```cpp
void atlas::input::input_system::dispatch(std::uint64_t frame, double time_seconds, std::span< const event > events, input_listener &listener)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/input/include/atlas/input/input_system.hpp#L139)

Ready events plus caller clock; no wait for samples.

<a name="classatlas_1_1input_1_1input__system_1afec7f4c762061a1be7d2a32affbb5a2d"></a>

### `reset`

```cpp
void atlas::input::input_system::reset()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/input/include/atlas/input/input_system.hpp#L142)

Explicit failed-dispatch recovery; neutralize state without observer callbacks.

<a name="classatlas_1_1input_1_1input__system_1a095a7abf2c09c9608af9df98aecf0208"></a>

### `statistics`

```cpp
input_statistics atlas::input::input_system::statistics() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/input/include/atlas/input/input_system.hpp#L143)

Owner observation outside callbacks.

