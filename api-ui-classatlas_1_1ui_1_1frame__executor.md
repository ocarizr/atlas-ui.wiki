# atlas::ui::frame_executor

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/ui/include/atlas/ui/frame_executor.hpp#L37)

One application-owned dispatcher; execute is synchronous and never waits from a worker.

## Public Func

<a name="classatlas_1_1ui_1_1frame__executor_1af58ae005487beef3d9a24827149203a9"></a>

### `frame_executor`

```cpp
atlas::ui::frame_executor::frame_executor(jobs::job_dispatcher dispatcher, frame_limits limits={}, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/ui/include/atlas/ui/frame_executor.hpp#L40)

Reserve bounded phase names.

<a name="classatlas_1_1ui_1_1frame__executor_1a4d9ff6937b391201ce324cf1126a6ded"></a>

### `~frame_executor`

```cpp
atlas::ui::frame_executor::~frame_executor()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/ui/include/atlas/ui/frame_executor.hpp#L44)

Destroy on the owner after returning from all callbacks.

<a name="classatlas_1_1ui_1_1frame__executor_1afd047169e6ec4c07da7a82f24c8f431e"></a>

### `frame_executor`

```cpp
atlas::ui::frame_executor::frame_executor(const frame_executor &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/ui/include/atlas/ui/frame_executor.hpp#L45)

A frame has one coordinator.

<a name="classatlas_1_1ui_1_1frame__executor_1ae67c9802869dd1629a5d8061097b8ee9"></a>

### `operator=`

```cpp
frame_executor & atlas::ui::frame_executor::operator=(const frame_executor &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/ui/include/atlas/ui/frame_executor.hpp#L46)

Never alias mutable frame state.

<a name="classatlas_1_1ui_1_1frame__executor_1ae7fae7749c0a0fdbcf2b329e37d49cf6"></a>

### `begin_frame`

```cpp
void atlas::ui::frame_executor::begin_frame(std::uint64_t frame, jobs::job_options options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/ui/include/atlas/ui/frame_executor.hpp#L47)

Explicit per-frame priority/token.

<a name="classatlas_1_1ui_1_1frame__executor_1a87e8c5c455a0c4b9b5713ef1545df6cf"></a>

### `end_frame`

```cpp
void atlas::ui::frame_executor::end_frame()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/ui/include/atlas/ui/frame_executor.hpp#L49)

Require all attempted phases succeeded; no job can escape this boundary.

<a name="classatlas_1_1ui_1_1frame__executor_1aded7238d3588f2688fc5c94f4a75d9db"></a>

### `statistics`

```cpp
frame_statistics atlas::ui::frame_executor::statistics() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/ui/include/atlas/ui/frame_executor.hpp#L50)

Owner-only, non-reentrant observations.

<a name="classatlas_1_1ui_1_1frame__executor_1a0d3de6f0c3bd5a81992d0b6619ca4ac2"></a>

### `dispatch`

```cpp
template <typename Function>
void atlas::ui::frame_executor::dispatch(std::string_view name, Function function)
requires std::invocable<Function&> && std::destructible<Function>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/ui/include/atlas/ui/frame_executor.hpp#L54)

Run lightweight command/event production or publication on the calling owner.

<a name="classatlas_1_1ui_1_1frame__executor_1acc604e57ee6f33d9992f1b77274fe696"></a>

### `run_phase`

```cpp
template <typename Output, typename Input, typename Function>
phase_results< Output > atlas::ui::frame_executor::run_phase(std::string_view name, std::span< const Input > inputs, Function function)
requires std::default_initializable<Output> && std::destructible<Function> && (std::is_empty_v<Function> || (std::is_pointer_v<Function> && std::is_function_v<std::remove_pointer_t<Function>>)) && std::invocable<Function&, const phase_range<Input, Output>&> && std::same_as<std::invoke_result_t<Function&, const phase_range<Input, Output>&>, void>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/ui/include/atlas/ui/frame_executor.hpp#L72)

Allocate privately, join accepted ranges, then publish immutable ordered outputs.

