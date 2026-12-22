# atlas::ui_content::animation_options

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/animation.hpp#L96)

Choose timing and deterministic layer composition.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1animation__options_1a5ed0004756baed134831e32d650abf6d"></a>

### `delay`

```cpp
animation_time atlas::ui_content::animation_options::delay {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/animation.hpp#L98)

Owner time before the first sample.

<a name="structatlas_1_1ui__content_1_1animation__options_1a34ed45bc10c5fe4eb2671a86bd769706"></a>

### `start`

```cpp
animation_time atlas::ui_content::animation_options::start {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/animation.hpp#L99)

Inclusive lower endpoint in clip time.

<a name="structatlas_1_1ui__content_1_1animation__options_1a6a338a033f82a77938b2d439255b7c63"></a>

### `end`

```cpp
std::optional<animation_time> atlas::ui_content::animation_options::end {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/animation.hpp#L100)

Upper endpoint, defaulting to clip duration.

<a name="structatlas_1_1ui__content_1_1animation__options_1a3af7919aa9073d152f36401d2727a3a6"></a>

### `repeat`

```cpp
animation_repeat atlas::ui_content::animation_options::repeat = animation_repeat::once
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/animation.hpp#L101)

End behavior.

<a name="structatlas_1_1ui__content_1_1animation__options_1aa9d832a0e889e015c2fd97b10ea7d568"></a>

### `traversals`

```cpp
std::uint32_t atlas::ui_content::animation_options::traversals = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/animation.hpp#L102)

Zero uses one for once and unlimited otherwise.

<a name="structatlas_1_1ui__content_1_1animation__options_1aa8e55ad175fd53be212f9dbf783da6d6"></a>

### `rate_percent`

```cpp
std::uint32_t atlas::ui_content::animation_options::rate_percent = 100
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/animation.hpp#L103)

Positive playback speed.

<a name="structatlas_1_1ui__content_1_1animation__options_1a9499cb2ff07de18148ead4617a91c050"></a>

### `priority`

```cpp
std::int32_t atlas::ui_content::animation_options::priority = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/animation.hpp#L104)

Higher layers compose last.

<a name="structatlas_1_1ui__content_1_1animation__options_1ac7ff4489087bb4428e753b175f03b971"></a>

### `weight`

```cpp
float atlas::ui_content::animation_options::weight = 1
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/animation.hpp#L105)

Blend from lower layers to the evaluated sample.

<a name="structatlas_1_1ui__content_1_1animation__options_1a98f0d287b963d7f425933501ba1fe683"></a>

### `backwards`

```cpp
bool atlas::ui_content::animation_options::backwards = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/animation.hpp#L106)

Start at the upper endpoint.

<a name="structatlas_1_1ui__content_1_1animation__options_1a55c04af550910843b1c30773f7052896"></a>

### `restore`

```cpp
bool atlas::ui_content::animation_options::restore = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/animation.hpp#L107)

Release to the captured base on completion or cancellation.

<a name="structatlas_1_1ui__content_1_1animation__options_1a7ae3c3b6e97c7bf1634036a5fcebbfb2"></a>

### `additive`

```cpp
bool atlas::ui_content::animation_options::additive = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/animation.hpp#L108)

Add the offset from the first key on compatible channels.

