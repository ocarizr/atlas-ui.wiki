# atlas::mvvm::collection_view

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/collection.hpp#L26)

Copyable immutable capture; safe to publish to workers. Last-release deallocation must obey the injected resource's threading contract.

## Public Func

<a name="classatlas_1_1mvvm_1_1collection__view_1a3b43e57fa936750eb2bcb8d6c2c3b4da"></a>

### `collection_view`

```cpp
atlas::mvvm::collection_view::collection_view(const collection_view &)=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/collection.hpp#L29)

Retain immutable storage.

<a name="classatlas_1_1mvvm_1_1collection__view_1af2d9f94a6465cb304627b20b943d72d5"></a>

### `operator=`

```cpp
collection_view & atlas::mvvm::collection_view::operator=(const collection_view &)=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/collection.hpp#L30)

Retain immutable storage.

<a name="classatlas_1_1mvvm_1_1collection__view_1a22e223ac6b168f5799229159d3a885a6"></a>

### `size`

```cpp
std::size_t atlas::mvvm::collection_view::size() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/collection.hpp#L31)

Ordered item count.

<a name="classatlas_1_1mvvm_1_1collection__view_1a53fba5a9a34f6459b616c555363da6b2"></a>

### `collection`

```cpp
collection_handle atlas::mvvm::collection_view::collection() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/collection.hpp#L33)

Exact layout identity, including empty captures.

<a name="classatlas_1_1mvvm_1_1collection__view_1af25f16a3e0ec45fe3725ed09027523b8"></a>

### `item`

```cpp
item_handle atlas::mvvm::collection_view::item(std::size_t position) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/collection.hpp#L34)

Checked ordered identity.

<a name="classatlas_1_1mvvm_1_1collection__view_1aee3fd2517985fd1e5bc50a39fac9e28d"></a>

### `find`

```cpp
item_handle atlas::mvvm::collection_view::find(std::uint64_t key) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/collection.hpp#L35)

Checked key lookup, no string wiring.

<a name="classatlas_1_1mvvm_1_1collection__view_1ae42853020669f2bd52cbd453d4f56c44"></a>

### `read`

```cpp
const value & atlas::mvvm::collection_view::read(item_handle item, item_field_handle field) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/collection.hpp#L36)

Borrow while view lives.

<a name="classatlas_1_1mvvm_1_1collection__view_1a3476c0df16dc5e5a1d6d9eb3b5ad99bc"></a>

### `boolean`

```cpp
bool atlas::mvvm::collection_view::boolean(item_handle item, item_field_handle field) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/collection.hpp#L38)

Checked logical read.

<a name="classatlas_1_1mvvm_1_1collection__view_1a3ef6160bfc158bc5594125b8a736cc82"></a>

### `integer`

```cpp
std::int64_t atlas::mvvm::collection_view::integer(item_handle item, item_field_handle field) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/collection.hpp#L39)

Checked integer read.

<a name="classatlas_1_1mvvm_1_1collection__view_1a19e618aeb2713ad3b5e379c9b1841535"></a>

### `number`

```cpp
double atlas::mvvm::collection_view::number(item_handle item, item_field_handle field) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/collection.hpp#L41)

Checked finite number.

<a name="classatlas_1_1mvvm_1_1collection__view_1a762fb27a4dda21726e612585abc134bb"></a>

### `text`

```cpp
std::string_view atlas::mvvm::collection_view::text(item_handle item, item_field_handle field) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/collection.hpp#L42)

Immutable text borrow.

