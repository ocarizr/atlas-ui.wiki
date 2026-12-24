# atlas::ui::command_buffer

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/ui/include/atlas/ui/commands.hpp#L162)

Owner-thread command producer; no tree mutation, worker submission or implicit scheduler.

## Public Func

<a name="classatlas_1_1ui_1_1command__buffer_1aeae09b10d252f6eea0f46ee4651eac52"></a>

### `command_buffer`

```cpp
atlas::ui::command_buffer::command_buffer(command_limits limits={}, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/ui/include/atlas/ui/commands.hpp#L165)

Reserve bounded storage.

<a name="classatlas_1_1ui_1_1command__buffer_1a840a32edc801f66692d6f64beef27696"></a>

### `~command_buffer`

```cpp
atlas::ui::command_buffer::~command_buffer()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/ui/include/atlas/ui/commands.hpp#L168)

Stop all callers before destruction; destroy on its owner thread.

<a name="classatlas_1_1ui_1_1command__buffer_1a078908d78d2a8c7cd96d5d6a0e110610"></a>

### `command_buffer`

```cpp
atlas::ui::command_buffer::command_buffer(const command_buffer &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/ui/include/atlas/ui/commands.hpp#L169)

One serial producer owns admission.

<a name="classatlas_1_1ui_1_1command__buffer_1a7d600ba6f00175f1be5820ec72ba9c84"></a>

### `operator=`

```cpp
command_buffer & atlas::ui::command_buffer::operator=(const command_buffer &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/ui/include/atlas/ui/commands.hpp#L170)

Ownership cannot be copied.

<a name="classatlas_1_1ui_1_1command__buffer_1aa4eb6f8be9fb5b4f58f06c1d8d6cd42d"></a>

### `begin_frame`

```cpp
void atlas::ui::command_buffer::begin_frame(std::uint64_t frame)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/ui/include/atlas/ui/commands.hpp#L171)

Require increasing identity and no pending writes.

<a name="classatlas_1_1ui_1_1command__buffer_1a78c0af868cdc1f3e31a1f003db2afd3f"></a>

### `set`

```cpp
void atlas::ui::command_buffer::set(element_handle target, property field, property_value value, std::uint64_t producer)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/ui/include/atlas/ui/commands.hpp#L172)

Validate before appending; never mutate live UI state.

<a name="classatlas_1_1ui_1_1command__buffer_1a94575d290422836d5584d6d9574ec059"></a>

### `capacity_for`

```cpp
command_capacity atlas::ui::command_buffer::capacity_for(std::size_t writes) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/ui/include/atlas/ui/commands.hpp#L175)

Inspect the remaining budget on the owner of an open frame.

<a name="classatlas_1_1ui_1_1command__buffer_1a01d4ec2f0bbc806039776119a70111e2"></a>

### `require_capacity`

```cpp
void atlas::ui::command_buffer::require_capacity(std::size_t writes) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/ui/include/atlas/ui/commands.hpp#L176)

Preflight a group of validated writes.

<a name="classatlas_1_1ui_1_1command__buffer_1a6d7fc193668c7d62eb423b41365454a1"></a>

### `seal`

```cpp
command_batch atlas::ui::command_buffer::seal()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/ui/include/atlas/ui/commands.hpp#L178)

Strong exception guarantee; publish winners/conflicts, retain history.

<a name="classatlas_1_1ui_1_1command__buffer_1ac4951254c03f46e79ec8e9607095c677"></a>

### `discard_pending`

```cpp
void atlas::ui::command_buffer::discard_pending()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/ui/include/atlas/ui/commands.hpp#L179)

Roll back only unsealed writes after a dispatch failure.

<a name="classatlas_1_1ui_1_1command__buffer_1a95186a4e40455e7df7ca4b71d498ca12"></a>

### `pending`

```cpp
std::size_t atlas::ui::command_buffer::pending() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/ui/include/atlas/ui/commands.hpp#L180)

Owner-thread observation; no synchronization guarantee.

