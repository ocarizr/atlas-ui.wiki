# atlas::mvvm::subscription

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/mvvm/include/atlas/mvvm/view_model.hpp#L56)

Subscription token is instance-bound and never reused.

## Public Attrib

<a name="structatlas_1_1mvvm_1_1subscription_1aa11b0347e62cb05d393b211f5cac8b12"></a>

### `instance`

```cpp
std::uint64_t atlas::mvvm::subscription::instance = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/mvvm/include/atlas/mvvm/view_model.hpp#L58)

Model owner identity.

<a name="structatlas_1_1mvvm_1_1subscription_1a85a0c9a6e9dc14e7c8542e6bf8ff36ea"></a>

### `sequence`

```cpp
std::uint64_t atlas::mvvm::subscription::sequence = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/mvvm/include/atlas/mvvm/view_model.hpp#L59)

Nonzero monotonically assigned token.

