# atlas::mvvm::definition

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/mvvm/include/atlas/mvvm/schema.hpp#L80)

Serializable editor data, independent of widgets, renderer and native types.

## Public Attrib

<a name="structatlas_1_1mvvm_1_1definition_1a69504e4fd61ab2c7838174fe42e8fd46"></a>

### `name`

```cpp
std::string atlas::mvvm::definition::name
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/mvvm/include/atlas/mvvm/schema.hpp#L82)

ViewModel definition identity/name.

<a name="structatlas_1_1mvvm_1_1definition_1ae02b696d3132e1282d9721fb1be44a1d"></a>

### `fields`

```cpp
std::vector<field_definition> atlas::mvvm::definition::fields {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/mvvm/include/atlas/mvvm/schema.hpp#L83)

Editable typed default values.

<a name="structatlas_1_1mvvm_1_1definition_1a2760b513132a057d06262150ad9f6017"></a>

### `actions`

```cpp
std::vector<signal_definition> atlas::mvvm::definition::actions {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/mvvm/include/atlas/mvvm/schema.hpp#L84)

Invocable input protocol.

<a name="structatlas_1_1mvvm_1_1definition_1aa613b7fc3b458485269789681acc2b90"></a>

### `events`

```cpp
std::vector<signal_definition> atlas::mvvm::definition::events {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/mvvm/include/atlas/mvvm/schema.hpp#L85)

Explicit output protocol.

<a name="structatlas_1_1mvvm_1_1definition_1a62b753bd7bc580f258908d9746ccf6d5"></a>

### `collections`

```cpp
std::vector<collection_definition> atlas::mvvm::definition::collections {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/mvvm/include/atlas/mvvm/schema.hpp#L86)

Typed ordered item state.

