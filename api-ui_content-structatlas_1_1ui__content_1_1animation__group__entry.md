# atlas::ui_content::animation_group_entry

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/ui_content/include/atlas/ui_content/animation.hpp#L91)

One reusable clip with its own options within a timed group.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1animation__group__entry_1a8d2dc5933026f49603f31526a6408155"></a>

### `clip`

```cpp
const animation_clip& atlas::ui_content::animation_group_entry::clip
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/ui_content/include/atlas/ui_content/animation.hpp#L93)

Borrowed during group admission.

<a name="structatlas_1_1ui__content_1_1animation__group__entry_1a6d3d6a8d0243b84d65fc2517f22e8a79"></a>

### `options`

```cpp
animation_options atlas::ui_content::animation_group_entry::options {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/ui_content/include/atlas/ui_content/animation.hpp#L94)

In parallel groups the delay can stagger entry.

