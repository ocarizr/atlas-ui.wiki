# atlas::ui::requested_properties

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/ui/include/atlas/ui/element_state.hpp#L11)

Committed local requests; no computed layout or inherited visibility is evaluated.

## Public Attrib

<a name="structatlas_1_1ui_1_1requested__properties_1ae0388189b685aa8fec2b16153e60a13f"></a>

### `width`

```cpp
float atlas::ui::requested_properties::width = 0.f
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/ui/include/atlas/ui/element_state.hpp#L13)

Finite nonnegative requested width.

<a name="structatlas_1_1ui_1_1requested__properties_1a4e992acfbf6977f722cdd7a5d2f0c857"></a>

### `height`

```cpp
float atlas::ui::requested_properties::height = 0.f
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/ui/include/atlas/ui/element_state.hpp#L14)

Finite nonnegative requested height.

<a name="structatlas_1_1ui_1_1requested__properties_1ad1650952022dfc0fa21c1ec032179845"></a>

### `opacity`

```cpp
float atlas::ui::requested_properties::opacity = 1.f
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/ui/include/atlas/ui/element_state.hpp#L15)

Local opacity in [0, 1].

<a name="structatlas_1_1ui_1_1requested__properties_1acdb1c1e6937272a650a9cda81071309e"></a>

### `visible`

```cpp
bool atlas::ui::requested_properties::visible = true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/ui/include/atlas/ui/element_state.hpp#L16)

Local visibility, independent of parent visibility and culling.

## Public Func

<a name="structatlas_1_1ui_1_1requested__properties_1aaf7eff3eacdf5f9744d4c70b32868f5c"></a>

### `operator==`

```cpp
bool atlas::ui::requested_properties::operator==(const requested_properties &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/ui/include/atlas/ui/element_state.hpp#L17)

Compare complete requests.

