# atlas::mvvm::collection_edit

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/mvvm/include/atlas/mvvm/collection.hpp#L62)

Transaction input; static constructors populate the relevant fields.

## Public Attrib

<a name="structatlas_1_1mvvm_1_1collection__edit_1a94cdf71a67fb186ccbd19dc6e51cd513"></a>

### `kind`

```cpp
collection_change_kind atlas::mvvm::collection_edit::kind {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/mvvm/include/atlas/mvvm/collection.hpp#L64)

Operation discriminator.

<a name="structatlas_1_1mvvm_1_1collection__edit_1a679a03f32640d11ccc7ff6aef4b9ad1a"></a>

### `item`

```cpp
item_handle atlas::mvvm::collection_edit::item {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/mvvm/include/atlas/mvvm/collection.hpp#L65)

Required live identity except for insertion.

<a name="structatlas_1_1mvvm_1_1collection__edit_1adf24508693bc2cbdc851c74573028695"></a>

### `position`

```cpp
std::size_t atlas::mvvm::collection_edit::position = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/mvvm/include/atlas/mvvm/collection.hpp#L66)

Insertion index or final move index.

<a name="structatlas_1_1mvvm_1_1collection__edit_1a04d8e03ac0f76199066a5a1835fb3769"></a>

### `field`

```cpp
item_field_handle atlas::mvvm::collection_edit::field {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/mvvm/include/atlas/mvvm/collection.hpp#L67)

Required for one-field changes.

<a name="structatlas_1_1mvvm_1_1collection__edit_1ac0f2df098020cd6979bc49088fb066a4"></a>

### `record`

```cpp
item_record atlas::mvvm::collection_edit::record {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/mvvm/include/atlas/mvvm/collection.hpp#L68)

Inserted key/values, replacement values or one field value.

## Public Static Func

<a name="structatlas_1_1mvvm_1_1collection__edit_1a97f23a00b05d9283de8ab3b0d059f131"></a>

### `insert`

```cpp
static collection_edit atlas::mvvm::collection_edit::insert(std::size_t position, item_record record)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/mvvm/include/atlas/mvvm/collection.hpp#L69)

Insert complete record.

<a name="structatlas_1_1mvvm_1_1collection__edit_1aa561e15b9cb415621c61ff7cc4b83369"></a>

### `remove`

```cpp
static collection_edit atlas::mvvm::collection_edit::remove(item_handle item)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/mvvm/include/atlas/mvvm/collection.hpp#L71)

Retire a live generation.

<a name="structatlas_1_1mvvm_1_1collection__edit_1a2992f87cb6252326c7c88b0719e066a3"></a>

### `move`

```cpp
static collection_edit atlas::mvvm::collection_edit::move(item_handle item, std::size_t position)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/mvvm/include/atlas/mvvm/collection.hpp#L72)

Reorder a live item.

<a name="structatlas_1_1mvvm_1_1collection__edit_1a8017c73e57c2091166d5778f62369d4f"></a>

### `replace`

```cpp
static collection_edit atlas::mvvm::collection_edit::replace(item_handle item, std::vector< value > fields)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/mvvm/include/atlas/mvvm/collection.hpp#L73)

Replace values.

<a name="structatlas_1_1mvvm_1_1collection__edit_1aea6ebbee8d554edf821c868f51f2ed13"></a>

### `set`

```cpp
static collection_edit atlas::mvvm::collection_edit::set(item_handle item, item_field_handle field, value data)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/mvvm/include/atlas/mvvm/collection.hpp#L75)

Typed write.

