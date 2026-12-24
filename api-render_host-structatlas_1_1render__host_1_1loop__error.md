# atlas::render_host::loop_error

[Library index](library-render_host)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/render_host/include/atlas/render_host/render_loop.hpp#L35)

Stable failure identity, copied only after completed cleanup.

## Public Attrib

<a name="structatlas_1_1render__host_1_1loop__error_1a9c40abe6b52a40757eb7878f7d552481"></a>

### `phase`

```cpp
loop_phase atlas::render_host::loop_error::phase = loop_phase::pending
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/render_host/include/atlas/render_host/render_loop.hpp#L37)

Original worker operation.

<a name="structatlas_1_1render__host_1_1loop__error_1abbec6e18437c6280147be0e9bb6cca3e"></a>

### `code`

```cpp
loop_errc atlas::render_host::loop_error::code = loop_errc::not_ready
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/render_host/include/atlas/render_host/render_loop.hpp#L38)

Failure classification.

<a name="structatlas_1_1render__host_1_1loop__error_1a2a2db5d3cc4d6a2e87a58d8457b623b0"></a>

### `frame_id`

```cpp
std::uint64_t atlas::render_host::loop_error::frame_id = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/render_host/include/atlas/render_host/render_loop.hpp#L39)

Accepted frame ID for render failures only.

