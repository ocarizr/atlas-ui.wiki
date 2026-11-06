# atlas::diagnostics::metrics_options

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L31)

Immutable limits for retained series, attributes and UTF-8 label sizes.

## Public Attrib

<a name="structatlas_1_1diagnostics_1_1metrics__options_1a24abaff9678aeb4a6a2bafd666cf0ba3"></a>

### `enabled`

```cpp
bool atlas::diagnostics::metrics_options::enabled {true}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L35)

Whether this explicitly created registry accepts observations/reports; it starts no sampler or transport.

<a name="structatlas_1_1diagnostics_1_1metrics__options_1a4fd869d7b8d75d0e92e838151ccaf9a0"></a>

### `max_series`

```cpp
std::size_t atlas::diagnostics::metrics_options::max_series {1024}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L37)

Maximum distinct metric name/attribute combinations retained by this registry.

<a name="structatlas_1_1diagnostics_1_1metrics__options_1a4bc2557c6d5bf9109089c6d1a1a76ae3"></a>

### `max_attributes`

```cpp
std::size_t atlas::diagnostics::metrics_options::max_attributes {8}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L39)

Maximum dimension pairs per metric series; zero permits unlabelled series only.

<a name="structatlas_1_1diagnostics_1_1metrics__options_1aebfacb8961d0a04bc4e1fd30b64165b8"></a>

### `max_text_bytes`

```cpp
std::size_t atlas::diagnostics::metrics_options::max_text_bytes {256}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L41)

Maximum UTF-8 bytes in each metric name, dimension key or dimension value.

