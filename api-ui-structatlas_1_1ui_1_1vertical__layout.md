# atlas::ui::vertical_layout

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/ui/include/atlas/ui/panel_layout.hpp#L47)

Natural-height child slots.

## Public Attrib

<a name="structatlas_1_1ui_1_1vertical__layout_1a595a7ffad788bd1bfa7e16102b182585"></a>

### `spacing`

```cpp
float atlas::ui::vertical_layout::spacing = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/ui/include/atlas/ui/panel_layout.hpp#L49)

Finite nonnegative gap between children.

<a name="structatlas_1_1ui_1_1vertical__layout_1a3f8c3b91c46e099fbf71c0762caa7cf4"></a>

### `distribution`

```cpp
stack_distribution atlas::ui::vertical_layout::distribution = stack_distribution::start
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/ui/include/atlas/ui/panel_layout.hpp#L50)

Remaining-space placement.

<a name="structatlas_1_1ui_1_1vertical__layout_1a24b61287a2d4ffe706dc187c0055e5b9"></a>

### `fill`

```cpp
stack_fill atlas::ui::vertical_layout::fill = stack_fill::none
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/ui/include/atlas/ui/panel_layout.hpp#L51)

Explicit growth policy.

<a name="structatlas_1_1ui_1_1vertical__layout_1a9013ad7fd46f466b31124e0adbc8f198"></a>

### `overflow`

```cpp
stack_overflow atlas::ui::vertical_layout::overflow = stack_overflow::allow
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/ui/include/atlas/ui/panel_layout.hpp#L52)

Explicit deficit policy.

## Public Func

<a name="structatlas_1_1ui_1_1vertical__layout_1acf59e521709067b57bff4f9cdb690286"></a>

### `operator==`

```cpp
bool atlas::ui::vertical_layout::operator==(const vertical_layout &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/ui/include/atlas/ui/panel_layout.hpp#L53)

Exact policy equality.

