# atlas::mvvm::definition

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/999ae63f1dbdffc390cff4a43c7377a561aac7bf/libs/mvvm/include/atlas/mvvm/schema.hpp#L50)

Serializable editor data, independent of widgets, renderer and native types.

## Public Attrib

<a name="structatlas_1_1mvvm_1_1definition_1a69504e4fd61ab2c7838174fe42e8fd46"></a>

### `name`

```cpp
std::string atlas::mvvm::definition::name
```

[Source](https://github.com/ocarizr/atlas-ui/blob/999ae63f1dbdffc390cff4a43c7377a561aac7bf/libs/mvvm/include/atlas/mvvm/schema.hpp#L52)

ViewModel definition identity/name.

<a name="structatlas_1_1mvvm_1_1definition_1ae02b696d3132e1282d9721fb1be44a1d"></a>

### `fields`

```cpp
std::vector<field_definition> atlas::mvvm::definition::fields {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/999ae63f1dbdffc390cff4a43c7377a561aac7bf/libs/mvvm/include/atlas/mvvm/schema.hpp#L53)

Editable typed default values.

<a name="structatlas_1_1mvvm_1_1definition_1a2760b513132a057d06262150ad9f6017"></a>

### `actions`

```cpp
std::vector<signal_definition> atlas::mvvm::definition::actions {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/999ae63f1dbdffc390cff4a43c7377a561aac7bf/libs/mvvm/include/atlas/mvvm/schema.hpp#L54)

Invocable input protocol.

<a name="structatlas_1_1mvvm_1_1definition_1aa613b7fc3b458485269789681acc2b90"></a>

### `events`

```cpp
std::vector<signal_definition> atlas::mvvm::definition::events {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/999ae63f1dbdffc390cff4a43c7377a561aac7bf/libs/mvvm/include/atlas/mvvm/schema.hpp#L55)

Explicit output protocol.

