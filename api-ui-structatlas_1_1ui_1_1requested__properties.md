# atlas::ui::requested_properties

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui/include/atlas/ui/element_state.hpp#L14)

Committed local requests; no computed layout or inherited visibility is evaluated.

## Public Attrib

<a name="structatlas_1_1ui_1_1requested__properties_1ae0388189b685aa8fec2b16153e60a13f"></a>

### `width`

```cpp
float atlas::ui::requested_properties::width = 0.f
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui/include/atlas/ui/element_state.hpp#L16)

Finite nonnegative requested width.

<a name="structatlas_1_1ui_1_1requested__properties_1a4e992acfbf6977f722cdd7a5d2f0c857"></a>

### `height`

```cpp
float atlas::ui::requested_properties::height = 0.f
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui/include/atlas/ui/element_state.hpp#L17)

Finite nonnegative requested height.

<a name="structatlas_1_1ui_1_1requested__properties_1ad1650952022dfc0fa21c1ec032179845"></a>

### `opacity`

```cpp
float atlas::ui::requested_properties::opacity = 1.f
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui/include/atlas/ui/element_state.hpp#L18)

Local opacity in [0, 1].

<a name="structatlas_1_1ui_1_1requested__properties_1acdb1c1e6937272a650a9cda81071309e"></a>

### `visible`

```cpp
bool atlas::ui::requested_properties::visible = true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui/include/atlas/ui/element_state.hpp#L19)

Local visibility, independent of parent visibility and culling.

<a name="structatlas_1_1ui_1_1requested__properties_1ab6abb379fc16ec2367ec1b71a306624d"></a>

### `width_fixed`

```cpp
bool atlas::ui::requested_properties::width_fixed = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui/include/atlas/ui/element_state.hpp#L20)

Explicit zero differs from automatic width.

<a name="structatlas_1_1ui_1_1requested__properties_1a8c4c9d5b1865b5898cfc03702e18fe23"></a>

### `height_fixed`

```cpp
bool atlas::ui::requested_properties::height_fixed = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui/include/atlas/ui/element_state.hpp#L21)

Monostate restores automatic height.

## Public Func

<a name="structatlas_1_1ui_1_1requested__properties_1aaf7eff3eacdf5f9744d4c70b32868f5c"></a>

### `operator==`

```cpp
bool atlas::ui::requested_properties::operator==(const requested_properties &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui/include/atlas/ui/element_state.hpp#L22)

Compare complete requests.

