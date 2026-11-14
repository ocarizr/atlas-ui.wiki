# atlas::ui_content::animation_event

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/ui_content/include/atlas/ui_content/animation.hpp#L119)

Stable notification ordered by player creation and then traversal.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1animation__event_1aefc7618aa0096a61b3f5c63a3bc24e7e"></a>

### `player`

```cpp
animation_handle atlas::ui_content::animation_event::player
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/ui_content/include/atlas/ui_content/animation.hpp#L121)

Source playback identity.

<a name="structatlas_1_1ui__content_1_1animation__event_1a641a6f42343984a9e8beb6fe6af7830c"></a>

### `kind`

```cpp
animation_event_kind atlas::ui_content::animation_event::kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/ui_content/include/atlas/ui_content/animation.hpp#L122)

Marker or lifecycle edge.

<a name="structatlas_1_1ui__content_1_1animation__event_1aed3e6991e87a15e7c0144610f28ef95d"></a>

### `marker`

```cpp
std::uint32_t atlas::ui_content::animation_event::marker = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/ui_content/include/atlas/ui_content/animation.hpp#L123)

Nonzero only for markers.

