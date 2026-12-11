# atlas::ui_content::animation_key

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui_content/include/atlas/ui_content/animation.hpp#L27)

An absolute scalar sample with outgoing interpolation.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1animation__key_1a3698500c5fcd442fe267f6ae14cbb832"></a>

### `time`

```cpp
animation_time atlas::ui_content::animation_key::time
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui_content/include/atlas/ui_content/animation.hpp#L29)

Time relative to the clip start.

<a name="structatlas_1_1ui__content_1_1animation__key_1a0b31d203daff4cbb05726f3989c3b952"></a>

### `value`

```cpp
float atlas::ui_content::animation_key::value
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui_content/include/atlas/ui_content/animation.hpp#L30)

Value in the target property's units.

<a name="structatlas_1_1ui__content_1_1animation__key_1ab1cfb8dbd705f955ca84fc2d7c02970c"></a>

### `curve`

```cpp
animation_curve atlas::ui_content::animation_key::curve = animation_curve::linear
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui_content/include/atlas/ui_content/animation.hpp#L31)

Segment rule after this key.

<a name="structatlas_1_1ui__content_1_1animation__key_1aa65f8252ed2722467f4f079c641c8e4a"></a>

### `controls`

```cpp
std::array<float, 2> atlas::ui_content::animation_key::controls {0.33333334f, 0.66666669f}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui_content/include/atlas/ui_content/animation.hpp#L32)

Normalized cubic value controls.

