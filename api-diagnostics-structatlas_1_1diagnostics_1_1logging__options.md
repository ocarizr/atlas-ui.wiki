# atlas::diagnostics::logging_options

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L39)

Immutable severity, category, queue and delegated-rotation configuration for one logger.

## Public Attrib

<a name="structatlas_1_1diagnostics_1_1logging__options_1a8e19d21a59cb45f2cf360cf7381a4e0a"></a>

### `level`

```cpp
log_level atlas::diagnostics::logging_options::level {log_level::info}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L42)

Default minimum severity; category overrides may select a different threshold.

<a name="structatlas_1_1diagnostics_1_1logging__options_1abe1ce3da27f8e8fb8be614b7bb3389f9"></a>

### `asynchronous`

```cpp
bool atlas::diagnostics::logging_options::asynchronous {true}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L44)

Whether an explicitly constructed logger uses its private bounded backend thread.

<a name="structatlas_1_1diagnostics_1_1logging__options_1a58b4c7522450b29e331a42e612a66a2f"></a>

### `queue_capacity`

```cpp
std::size_t atlas::diagnostics::logging_options::queue_capacity {4096}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L46)

Maximum pending asynchronous log messages before oldest-message overflow.

<a name="structatlas_1_1diagnostics_1_1logging__options_1a086372cb323ec24d98f6d8c5ae3f1204"></a>

### `max_categories`

```cpp
std::size_t atlas::diagnostics::logging_options::max_categories {64}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L48)

Maximum user-created logging categories, excluding the internal flush control logger.

<a name="structatlas_1_1diagnostics_1_1logging__options_1a004119fa2f6d5c97b0c4901db12159a0"></a>

### `max_message_bytes`

```cpp
std::size_t atlas::diagnostics::logging_options::max_message_bytes {16384}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L50)

Largest accepted message payload in bytes.

<a name="structatlas_1_1diagnostics_1_1logging__options_1afaf9918197602591a4c792a20708c642"></a>

### `rotation_bytes`

```cpp
std::size_t atlas::diagnostics::logging_options::rotation_bytes {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L52)

Delegated rotation threshold; zero disables archive rotation.

<a name="structatlas_1_1diagnostics_1_1logging__options_1ab4e695e0af790bbe5e748994cf724b34"></a>

### `retained_files`

```cpp
std::size_t atlas::diagnostics::logging_options::retained_files {3}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L54)

Requested archive retention supplied to a storage-owned rotating output.

<a name="structatlas_1_1diagnostics_1_1logging__options_1a5135c3899d1f2328765cf0c2a9f8245f"></a>

### `category_levels`

```cpp
std::vector<std::pair<std::string, log_level> > atlas::diagnostics::logging_options::category_levels
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L56)

Explicit per-category severity overrides with unique category names.

