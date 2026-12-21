# atlas::ui_content::authored_animation

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui_content/include/atlas/ui_content/animation.hpp#L78)

Reusable clip owned by the containing widget document.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1authored__animation_1ad074e25b294be923cbb1b7fdbfd8cc3d"></a>

### `id`

```cpp
std::string atlas::ui_content::authored_animation::id
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui_content/include/atlas/ui_content/animation.hpp#L80)

Stable local playback identity.

<a name="structatlas_1_1ui__content_1_1authored__animation_1a2312766856f1d609571b0106e53d88aa"></a>

### `name`

```cpp
std::string atlas::ui_content::authored_animation::name {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui_content/include/atlas/ui_content/animation.hpp#L81)

Optional display name.

<a name="structatlas_1_1ui__content_1_1authored__animation_1a5a4c01787a23f92776b6e927e50a9aad"></a>

### `clip`

```cpp
animation_clip atlas::ui_content::authored_animation::clip {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui_content/include/atlas/ui_content/animation.hpp#L82)

Shared runtime curve and marker representation.

<a name="structatlas_1_1ui__content_1_1authored__animation_1abba1944c2a07b975091be2ddd91c7f6b"></a>

### `trigger_model`

```cpp
std::string atlas::ui_content::authored_animation::trigger_model {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui_content/include/atlas/ui_content/animation.hpp#L83)

Optional local ViewModel context.

<a name="structatlas_1_1ui__content_1_1authored__animation_1a190e94c2337bb6f38fe3ff9ea340c73a"></a>

### `trigger_action`

```cpp
std::string atlas::ui_content::authored_animation::trigger_action {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui_content/include/atlas/ui_content/animation.hpp#L84)

Action that starts the clip.

