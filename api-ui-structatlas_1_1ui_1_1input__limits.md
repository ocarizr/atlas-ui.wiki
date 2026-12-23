# atlas::ui::input_limits

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/input_session.hpp#L142)

Metadata and command/scheduler allocations have separate accounting.

## Public Attrib

<a name="structatlas_1_1ui_1_1input__limits_1a7683a067d4cdbbfa4483a445a5632b1c"></a>

### `max_nodes`

```cpp
std::size_t atlas::ui::input_limits::max_nodes = 65536
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/input_session.hpp#L144)

Captured presentation bound, at most 65536.

<a name="structatlas_1_1ui_1_1input__limits_1a281bcb4ad564a101016a175da324fb48"></a>

### `max_bindings`

```cpp
std::size_t atlas::ui::input_limits::max_bindings = 1024
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/input_session.hpp#L145)

Registered handlers including pending retirement.

<a name="structatlas_1_1ui_1_1input__limits_1a2094e787c14256f09e971b3f8eb41338"></a>

### `max_events`

```cpp
std::size_t atlas::ui::input_limits::max_events = 256
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/input_session.hpp#L146)

Validated input packets per frame, at most 4096.

<a name="structatlas_1_1ui_1_1input__limits_1a0707a7fe520d75e08e656ce71b7a78f0"></a>

### `max_route_depth`

```cpp
std::size_t atlas::ui::input_limits::max_route_depth = 64
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/input_session.hpp#L147)

Maximum registered target ancestry, at most 65536.

<a name="structatlas_1_1ui_1_1input__limits_1a4f3828e38c0302fcd44b12b7e538b181"></a>

### `max_callbacks`

```cpp
std::size_t atlas::ui::input_limits::max_callbacks = 65536
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/input_session.hpp#L148)

Includes lifecycle/route/state deliveries per frame.

<a name="structatlas_1_1ui_1_1input__limits_1a7ac741ed10f336576c510dec8cefb0f0"></a>

### `max_navigation_candidates`

```cpp
std::size_t atlas::ui::input_limits::max_navigation_candidates = 1048576
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/input_session.hpp#L149)

Per-frame candidate visit budget.

