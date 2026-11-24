# atlas::mvvm::field_handle

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/mvvm/include/atlas/mvvm/schema.hpp#L68)

Checked slot identity shared by instances of one immutable schema.

## Public Attrib

<a name="structatlas_1_1mvvm_1_1field__handle_1a418d1d34ee1517251ee90fb96f729068"></a>

### `schema`

```cpp
std::uint64_t atlas::mvvm::field_handle::schema = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/mvvm/include/atlas/mvvm/schema.hpp#L70)

In-process schema generation, never a serialized asset ID.

<a name="structatlas_1_1mvvm_1_1field__handle_1ad9ad07146e7ac64ebd7014423dc1050c"></a>

### `index`

```cpp
std::uint32_t atlas::mvvm::field_handle::index = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/mvvm/include/atlas/mvvm/schema.hpp#L71)

Definition-order field index.

## Public Func

<a name="structatlas_1_1mvvm_1_1field__handle_1a0b53ea77227653c22d5abe1599f00a0f"></a>

### `operator==`

```cpp
bool atlas::mvvm::field_handle::operator==(const field_handle &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/mvvm/include/atlas/mvvm/schema.hpp#L72)

Compare full slot identity.

