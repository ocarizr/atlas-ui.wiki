# atlas::ui_content::animation_clip

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/51074eaae36b7e9b61611f6d60c3ea86c685906d/libs/ui_content/include/atlas/ui_content/animation.hpp#L51)

A host-supplied clip resolved to runtime handles when started.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1animation__clip_1a6051c7732728fb1c6bfcd23777ec8e80"></a>

### `duration`

```cpp
animation_time atlas::ui_content::animation_clip::duration
```

[Source](https://github.com/ocarizr/atlas-ui/blob/51074eaae36b7e9b61611f6d60c3ea86c685906d/libs/ui_content/include/atlas/ui_content/animation.hpp#L53)

Strictly positive playback duration.

<a name="structatlas_1_1ui__content_1_1animation__clip_1ad2a7affb3451ec1b6fd2895a710dd94d"></a>

### `tracks`

```cpp
std::vector<animation_track> atlas::ui_content::animation_clip::tracks
```

[Source](https://github.com/ocarizr/atlas-ui/blob/51074eaae36b7e9b61611f6d60c3ea86c685906d/libs/ui_content/include/atlas/ui_content/animation.hpp#L54)

One track per element/property.

<a name="structatlas_1_1ui__content_1_1animation__clip_1a9036046b98c551fe03524b89c00fee9e"></a>

### `markers`

```cpp
std::vector<animation_marker> atlas::ui_content::animation_clip::markers {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/51074eaae36b7e9b61611f6d60c3ea86c685906d/libs/ui_content/include/atlas/ui_content/animation.hpp#L55)

Sorted by time, ties preserve declaration order.

