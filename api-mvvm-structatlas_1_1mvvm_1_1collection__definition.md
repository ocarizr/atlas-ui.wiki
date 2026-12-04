# atlas::mvvm::collection_definition

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/mvvm/include/atlas/mvvm/schema.hpp#L57)

Independent collection namespace with a fixed typed item layout.

## Public Attrib

<a name="structatlas_1_1mvvm_1_1collection__definition_1a7389386b13c027f12181d7203c13d902"></a>

### `name`

```cpp
std::string atlas::mvvm::collection_definition::name
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/mvvm/include/atlas/mvvm/schema.hpp#L59)

Resolved once during wiring.

<a name="structatlas_1_1mvvm_1_1collection__definition_1a1c5bf9271fbcb1a0a7ee1fe746ac1f10"></a>

### `fields`

```cpp
std::vector<field_definition> atlas::mvvm::collection_definition::fields {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/mvvm/include/atlas/mvvm/schema.hpp#L60)

Item defaults also declare field types.

<a name="structatlas_1_1mvvm_1_1collection__definition_1a6b650f93aefa379aa7c04887725f19c9"></a>

### `items`

```cpp
std::vector<item_record> atlas::mvvm::collection_definition::items {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/mvvm/include/atlas/mvvm/schema.hpp#L61)

Initial ordered records, possibly empty.

