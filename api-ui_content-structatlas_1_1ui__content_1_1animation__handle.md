# atlas::ui_content::animation_handle

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/ui_content/include/atlas/ui_content/animation.hpp#L67)

Instance-local player identity, never reused by that instance.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1animation__handle_1adaa856d2a7bddd2d10b2da201f49681c"></a>

### `value`

```cpp
std::uint64_t atlas::ui_content::animation_handle::value = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/ui_content/include/atlas/ui_content/animation.hpp#L69)

Monotonic player sequence; zero is invalid.

<a name="structatlas_1_1ui__content_1_1animation__handle_1affa3428c99f72a1ba580d713d8a6649c"></a>

### `owner`

```cpp
std::uint64_t atlas::ui_content::animation_handle::owner = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/ui_content/include/atlas/ui_content/animation.hpp#L70)

Tree session identity.

## Public Func

<a name="structatlas_1_1ui__content_1_1animation__handle_1a5e37e528f2d7af5a5722a037d3aa5488"></a>

### `operator==`

```cpp
bool atlas::ui_content::animation_handle::operator==(const animation_handle &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/ui_content/include/atlas/ui_content/animation.hpp#L71)

Compare full identity.

