# atlas::ui_content::animation_event

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/animation.hpp#L170)

Stable notification ordered by player creation and then traversal.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1animation__event_1aefc7618aa0096a61b3f5c63a3bc24e7e"></a>

### `player`

```cpp
animation_handle atlas::ui_content::animation_event::player
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/animation.hpp#L172)

Source playback identity.

<a name="structatlas_1_1ui__content_1_1animation__event_1a641a6f42343984a9e8beb6fe6af7830c"></a>

### `kind`

```cpp
animation_event_kind atlas::ui_content::animation_event::kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/animation.hpp#L173)

Marker or lifecycle edge.

<a name="structatlas_1_1ui__content_1_1animation__event_1aed3e6991e87a15e7c0144610f28ef95d"></a>

### `marker`

```cpp
std::uint32_t atlas::ui_content::animation_event::marker = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/animation.hpp#L174)

Nonzero only for markers.

<a name="structatlas_1_1ui__content_1_1animation__event_1adb70cad1933730a6698944ec92118b52"></a>

### `name`

```cpp
std::string atlas::ui_content::animation_event::name {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/animation.hpp#L175)

Owned cue/handler for authored markers.

<a name="structatlas_1_1ui__content_1_1animation__event_1a94e11d00cb833658deb3967e718a2c44"></a>

### `target`

```cpp
animation_event_target atlas::ui_content::animation_event::target = animation_event_target::cue
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/animation.hpp#L176)

Route selected by the key.

<a name="structatlas_1_1ui__content_1_1animation__event_1adebce9466ca197c73c489162ca1371e3"></a>

### `entry`

```cpp
std::optional<entry_ticket> atlas::ui_content::animation_event::entry {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/animation.hpp#L177)

Scoped widget placement, if any.

