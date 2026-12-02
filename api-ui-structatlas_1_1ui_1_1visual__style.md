# atlas::ui::visual_style

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui/include/atlas/ui/visual_style.hpp#L10)

Metadata for any element; no rotation or scale is applied by layout.

## Public Attrib

<a name="structatlas_1_1ui_1_1visual__style_1a2628e3faa00a18f2c82ee851bd046481"></a>

### `origin`

```cpp
layout_point atlas::ui::visual_style::origin {0.5f, 0.5f}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui/include/atlas/ui/visual_style.hpp#L12)

Normalized border-relative origin in [0, 1] on each axis.

## Public Func

<a name="structatlas_1_1ui_1_1visual__style_1a6b5cc0b446f8cfec4caa93a5cfafc310"></a>

### `operator==`

```cpp
bool atlas::ui::visual_style::operator==(const visual_style &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui/include/atlas/ui/visual_style.hpp#L13)

Exact visual equality.

