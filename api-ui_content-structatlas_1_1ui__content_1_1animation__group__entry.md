# atlas::ui_content::animation_group_entry

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/ui_content/include/atlas/ui_content/animation.hpp#L112)

One reusable clip with its own options within a timed group.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1animation__group__entry_1a8d2dc5933026f49603f31526a6408155"></a>

### `clip`

```cpp
const animation_clip& atlas::ui_content::animation_group_entry::clip
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/ui_content/include/atlas/ui_content/animation.hpp#L114)

Borrowed during group admission.

<a name="structatlas_1_1ui__content_1_1animation__group__entry_1a6d3d6a8d0243b84d65fc2517f22e8a79"></a>

### `options`

```cpp
animation_options atlas::ui_content::animation_group_entry::options {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/ui_content/include/atlas/ui_content/animation.hpp#L115)

In parallel groups the delay can stagger entry.

