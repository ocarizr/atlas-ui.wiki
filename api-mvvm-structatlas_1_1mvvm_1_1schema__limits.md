# atlas::mvvm::schema_limits

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/0d725ebdbd9158ac5a16b3b0fac4ac72e5649329/libs/mvvm/include/atlas/mvvm/schema.hpp#L59)

Work and content limits applied before publishing immutable metadata.

## Public Attrib

<a name="structatlas_1_1mvvm_1_1schema__limits_1ab15a3fba36d6bb471e9734fb51241adb"></a>

### `max_fields`

```cpp
std::size_t atlas::mvvm::schema_limits::max_fields = 4096
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0d725ebdbd9158ac5a16b3b0fac4ac72e5649329/libs/mvvm/include/atlas/mvvm/schema.hpp#L61)

At most 65536 fields.

<a name="structatlas_1_1mvvm_1_1schema__limits_1a20b30702a53e7c2c8671720785c01ded"></a>

### `max_signals`

```cpp
std::size_t atlas::mvvm::schema_limits::max_signals = 1024
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0d725ebdbd9158ac5a16b3b0fac4ac72e5649329/libs/mvvm/include/atlas/mvvm/schema.hpp#L62)

At most 4096 in each signal namespace.

<a name="structatlas_1_1mvvm_1_1schema__limits_1a815e06a57311675e7e301ae2768cb153"></a>

### `max_parameters`

```cpp
std::size_t atlas::mvvm::schema_limits::max_parameters = 32
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0d725ebdbd9158ac5a16b3b0fac4ac72e5649329/libs/mvvm/include/atlas/mvvm/schema.hpp#L63)

At most 256 parameters per message.

<a name="structatlas_1_1mvvm_1_1schema__limits_1a3642692b3e6ea72914ecae3f0dae756f"></a>

### `max_text_bytes`

```cpp
std::size_t atlas::mvvm::schema_limits::max_text_bytes = 65536
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0d725ebdbd9158ac5a16b3b0fac4ac72e5649329/libs/mvvm/include/atlas/mvvm/schema.hpp#L64)

At most 1048576 per text value.

