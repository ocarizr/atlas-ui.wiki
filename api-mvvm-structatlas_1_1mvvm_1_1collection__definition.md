# atlas::mvvm::collection_definition

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/mvvm/include/atlas/mvvm/schema.hpp#L60)

Independent collection namespace with a fixed typed item layout.

## Public Attrib

<a name="structatlas_1_1mvvm_1_1collection__definition_1a7389386b13c027f12181d7203c13d902"></a>

### `name`

```cpp
std::string atlas::mvvm::collection_definition::name
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/mvvm/include/atlas/mvvm/schema.hpp#L62)

Resolved once during wiring.

<a name="structatlas_1_1mvvm_1_1collection__definition_1a1c5bf9271fbcb1a0a7ee1fe746ac1f10"></a>

### `fields`

```cpp
std::vector<field_definition> atlas::mvvm::collection_definition::fields {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/mvvm/include/atlas/mvvm/schema.hpp#L63)

Item defaults also declare field types.

<a name="structatlas_1_1mvvm_1_1collection__definition_1a6b650f93aefa379aa7c04887725f19c9"></a>

### `items`

```cpp
std::vector<item_record> atlas::mvvm::collection_definition::items {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/mvvm/include/atlas/mvvm/schema.hpp#L64)

Initial ordered records, possibly empty.

