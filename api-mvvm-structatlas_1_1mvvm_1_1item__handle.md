# atlas::mvvm::item_handle

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/mvvm/include/atlas/mvvm/collection.hpp#L10)

Instance-bound item identity; removal and reinsertion never reuse a generation.

## Public Attrib

<a name="structatlas_1_1mvvm_1_1item__handle_1a49291796a368165ad6a2173b8ffd3f91"></a>

### `instance`

```cpp
std::uint64_t atlas::mvvm::item_handle::instance = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/mvvm/include/atlas/mvvm/collection.hpp#L12)

Unique mutable model owner.

<a name="structatlas_1_1mvvm_1_1item__handle_1a057fbb698c04b89716320ebb380cf3ba"></a>

### `collection`

```cpp
collection_handle atlas::mvvm::item_handle::collection {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/mvvm/include/atlas/mvvm/collection.hpp#L13)

Fixed item layout.

<a name="structatlas_1_1mvvm_1_1item__handle_1a28ae3046f24dad803f4a46ab611ea0c0"></a>

### `key`

```cpp
std::uint64_t atlas::mvvm::item_handle::key = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/mvvm/include/atlas/mvvm/collection.hpp#L14)

Application key, independent of ordered position.

<a name="structatlas_1_1mvvm_1_1item__handle_1a0a74195eabb8b83f8e080910ffeab93d"></a>

### `generation`

```cpp
std::uint64_t atlas::mvvm::item_handle::generation = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/mvvm/include/atlas/mvvm/collection.hpp#L15)

Nonreused insertion generation.

## Public Func

<a name="structatlas_1_1mvvm_1_1item__handle_1a37b2731ddb58b05f4e90f4be5fbb17d0"></a>

### `operator==`

```cpp
bool atlas::mvvm::item_handle::operator==(const item_handle &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/mvvm/include/atlas/mvvm/collection.hpp#L16)

Full identity.

