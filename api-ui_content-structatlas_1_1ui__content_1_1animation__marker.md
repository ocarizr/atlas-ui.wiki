# atlas::ui_content::animation_marker

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/ui_content/include/atlas/ui_content/animation.hpp#L53)

A typed notification key relative to the clip start.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1animation__marker_1a29f8d22fe08829bed73666433f800792"></a>

### `time`

```cpp
animation_time atlas::ui_content::animation_marker::time
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/ui_content/include/atlas/ui_content/animation.hpp#L55)

Crossed during playback, silent during seek.

<a name="structatlas_1_1ui__content_1_1animation__marker_1af5ad402d6a1f615ba698acd69d244a81"></a>

### `id`

```cpp
std::uint32_t atlas::ui_content::animation_marker::id
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/ui_content/include/atlas/ui_content/animation.hpp#L56)

Nonzero application-defined marker identity.

<a name="structatlas_1_1ui__content_1_1animation__marker_1ac2c9d23d330416d180f31ea111c796d4"></a>

### `name`

```cpp
std::string atlas::ui_content::animation_marker::name {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/ui_content/include/atlas/ui_content/animation.hpp#L57)

Authored cue or handler name.

<a name="structatlas_1_1ui__content_1_1animation__marker_1ad5a8c382046699c20fa76e6dd4b1d646"></a>

### `target`

```cpp
animation_event_target atlas::ui_content::animation_marker::target = animation_event_target::cue
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/ui_content/include/atlas/ui_content/animation.hpp#L58)

Owner routing policy.

