# atlas::mvvm::collection_notification

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/c61f8e273a56b230da25ed691ba9447efa1357a2/libs/mvvm/include/atlas/mvvm/collection.hpp#L90)

One atomic publication; callbacks may retain either snapshot by copying it.

## Public Attrib

<a name="structatlas_1_1mvvm_1_1collection__notification_1aa66f12bf518c2b35d0b10bc04b2e09ab"></a>

### `before`

```cpp
collection_view atlas::mvvm::collection_notification::before
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c61f8e273a56b230da25ed691ba9447efa1357a2/libs/mvvm/include/atlas/mvvm/collection.hpp#L92)

Immutable state before the transaction.

<a name="structatlas_1_1mvvm_1_1collection__notification_1a4395a8fe436bc1e151a9e817ab103126"></a>

### `after`

```cpp
collection_view atlas::mvvm::collection_notification::after
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c61f8e273a56b230da25ed691ba9447efa1357a2/libs/mvvm/include/atlas/mvvm/collection.hpp#L93)

Complete committed state visible before the first callback.

<a name="structatlas_1_1mvvm_1_1collection__notification_1ab8c27d56543164cc256de2c12b53befc"></a>

### `changes`

```cpp
std::pmr::vector<collection_change> atlas::mvvm::collection_notification::changes
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c61f8e273a56b230da25ed691ba9447efa1357a2/libs/mvvm/include/atlas/mvvm/collection.hpp#L103)

Deterministic edit order, no equal writes.

## Public Func

<a name="structatlas_1_1mvvm_1_1collection__notification_1ab1ef27f794b56b3968d5a1eddfb8d328"></a>

### `collection_notification`

```cpp
atlas::mvvm::collection_notification::collection_notification(const collection_view &previous, std::pmr::memory_resource *memory, const collection_view &current)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c61f8e273a56b230da25ed691ba9447efa1357a2/libs/mvvm/include/atlas/mvvm/collection.hpp#L97)

Construct allocator storage in place using a throwing size constructor for debug proxies.

