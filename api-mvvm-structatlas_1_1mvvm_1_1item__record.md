# atlas::mvvm::item_record

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/mvvm/include/atlas/mvvm/schema.hpp#L50)

Complete typed item payload in declaration order; keys are nonzero and unique.

## Public Attrib

<a name="structatlas_1_1mvvm_1_1item__record_1a329e2f82a29165f021351edcb14bdf77"></a>

### `key`

```cpp
std::uint64_t atlas::mvvm::item_record::key = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/mvvm/include/atlas/mvvm/schema.hpp#L52)

Stable application identity, independent of position.

<a name="structatlas_1_1mvvm_1_1item__record_1a963069a00d517e8d99f8522797fc473a"></a>

### `fields`

```cpp
std::vector<value> atlas::mvvm::item_record::fields {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/mvvm/include/atlas/mvvm/schema.hpp#L53)

Exact schema field count and types.

