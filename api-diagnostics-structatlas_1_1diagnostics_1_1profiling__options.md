# atlas::diagnostics::profiling_options

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L22)

Capture enablement, event/string capacity and exported process identity.

## Public Attrib

<a name="structatlas_1_1diagnostics_1_1profiling__options_1a052d3879588ec163da95ca41d3c9a190"></a>

### `enabled`

```cpp
bool atlas::diagnostics::profiling_options::enabled {true}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L25)

Whether explicitly invoked profiling operations retain events.

<a name="structatlas_1_1diagnostics_1_1profiling__options_1a519d1ec6dd7447c7f36ec01bd9fa3705"></a>

### `max_events`

```cpp
std::size_t atlas::diagnostics::profiling_options::max_events {65536}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L27)

Maximum retained profiling events; new events beyond it are counted as dropped.

<a name="structatlas_1_1diagnostics_1_1profiling__options_1a257999433214674ab6c92b4e0e1a7400"></a>

### `max_string_bytes`

```cpp
std::size_t atlas::diagnostics::profiling_options::max_string_bytes {std::size_t{8} * 1024 * 1024}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L29)

Maximum retained profiling label/result bytes across admitted events.

<a name="structatlas_1_1diagnostics_1_1profiling__options_1af9f840ee9cae55e87bbed4c2b3d6d085"></a>

### `process_id`

```cpp
std::uint32_t atlas::diagnostics::profiling_options::process_id {1}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L31)

Explicit process identity written into Chrome trace events.

