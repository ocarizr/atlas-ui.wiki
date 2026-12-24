# atlas::mvvm::field_handle

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm/include/atlas/mvvm/schema.hpp#L105)

Checked slot identity shared by instances of one immutable schema.

## Public Attrib

<a name="structatlas_1_1mvvm_1_1field__handle_1a418d1d34ee1517251ee90fb96f729068"></a>

### `schema`

```cpp
std::uint64_t atlas::mvvm::field_handle::schema = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm/include/atlas/mvvm/schema.hpp#L107)

In-process schema generation, never a serialized asset ID.

<a name="structatlas_1_1mvvm_1_1field__handle_1ad9ad07146e7ac64ebd7014423dc1050c"></a>

### `index`

```cpp
std::uint32_t atlas::mvvm::field_handle::index = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm/include/atlas/mvvm/schema.hpp#L108)

Definition-order field index.

## Public Func

<a name="structatlas_1_1mvvm_1_1field__handle_1a0b53ea77227653c22d5abe1599f00a0f"></a>

### `operator==`

```cpp
bool atlas::mvvm::field_handle::operator==(const field_handle &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm/include/atlas/mvvm/schema.hpp#L109)

Compare full slot identity.

