# atlas::mvvm::schema_limits

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm/include/atlas/mvvm/schema.hpp#L93)

Work and content limits applied before publishing immutable metadata.

## Public Attrib

<a name="structatlas_1_1mvvm_1_1schema__limits_1ab15a3fba36d6bb471e9734fb51241adb"></a>

### `max_fields`

```cpp
std::size_t atlas::mvvm::schema_limits::max_fields = 4096
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm/include/atlas/mvvm/schema.hpp#L95)

At most 65536 fields.

<a name="structatlas_1_1mvvm_1_1schema__limits_1a20b30702a53e7c2c8671720785c01ded"></a>

### `max_signals`

```cpp
std::size_t atlas::mvvm::schema_limits::max_signals = 1024
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm/include/atlas/mvvm/schema.hpp#L96)

At most 4096 in each signal namespace.

<a name="structatlas_1_1mvvm_1_1schema__limits_1a815e06a57311675e7e301ae2768cb153"></a>

### `max_parameters`

```cpp
std::size_t atlas::mvvm::schema_limits::max_parameters = 32
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm/include/atlas/mvvm/schema.hpp#L97)

At most 256 parameters per message.

<a name="structatlas_1_1mvvm_1_1schema__limits_1a3642692b3e6ea72914ecae3f0dae756f"></a>

### `max_text_bytes`

```cpp
std::size_t atlas::mvvm::schema_limits::max_text_bytes = 65536
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm/include/atlas/mvvm/schema.hpp#L98)

At most 1048576 per text value.

<a name="structatlas_1_1mvvm_1_1schema__limits_1a5780e0358bd5892bcaa332fa849fddf0"></a>

### `max_collections`

```cpp
std::size_t atlas::mvvm::schema_limits::max_collections = 256
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm/include/atlas/mvvm/schema.hpp#L99)

At most 4096 collections.

<a name="structatlas_1_1mvvm_1_1schema__limits_1a75f73572283813cf7664f71d12ef9ca6"></a>

### `max_collection_items`

```cpp
std::size_t atlas::mvvm::schema_limits::max_collection_items = 4096
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm/include/atlas/mvvm/schema.hpp#L100)

At most 65536 items per snapshot.

<a name="structatlas_1_1mvvm_1_1schema__limits_1ac1acaef68556c9cfcefe8f08f7393e64"></a>

### `max_collection_values`

```cpp
std::size_t atlas::mvvm::schema_limits::max_collection_values = 65536
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm/include/atlas/mvvm/schema.hpp#L101)

At most 1048576 values per snapshot.

