# atlas::ui::requested_properties

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/c02a746d8a62c119bb4d1b93e04ccdc02cfdfd81/libs/ui/include/atlas/ui/element_tree.hpp#L11)

Committed requested properties; no computed layout state exists in this API.

## Public Attrib

<a name="structatlas_1_1ui_1_1requested__properties_1ae0388189b685aa8fec2b16153e60a13f"></a>

### `width`

```cpp
float atlas::ui::requested_properties::width = 0.f
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c02a746d8a62c119bb4d1b93e04ccdc02cfdfd81/libs/ui/include/atlas/ui/element_tree.hpp#L13)

Requested width, independent of any computed arrangement.

<a name="structatlas_1_1ui_1_1requested__properties_1a4e992acfbf6977f722cdd7a5d2f0c857"></a>

### `height`

```cpp
float atlas::ui::requested_properties::height = 0.f
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c02a746d8a62c119bb4d1b93e04ccdc02cfdfd81/libs/ui/include/atlas/ui/element_tree.hpp#L14)

Requested height, independent of any computed arrangement.

<a name="structatlas_1_1ui_1_1requested__properties_1ad1650952022dfc0fa21c1ec032179845"></a>

### `opacity`

```cpp
float atlas::ui::requested_properties::opacity = 1.f
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c02a746d8a62c119bb4d1b93e04ccdc02cfdfd81/libs/ui/include/atlas/ui/element_tree.hpp#L15)

Local opacity; inherited/computed opacity is not evaluated.

<a name="structatlas_1_1ui_1_1requested__properties_1acdb1c1e6937272a650a9cda81071309e"></a>

### `visible`

```cpp
bool atlas::ui::requested_properties::visible = true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c02a746d8a62c119bb4d1b93e04ccdc02cfdfd81/libs/ui/include/atlas/ui/element_tree.hpp#L16)

Local visibility request, not a computed culling result.

## Public Func

<a name="structatlas_1_1ui_1_1requested__properties_1aaf7eff3eacdf5f9744d4c70b32868f5c"></a>

### `operator==`

```cpp
bool atlas::ui::requested_properties::operator==(const requested_properties &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c02a746d8a62c119bb4d1b93e04ccdc02cfdfd81/libs/ui/include/atlas/ui/element_tree.hpp#L17)

Compare complete state.

