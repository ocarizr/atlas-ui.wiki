# atlas::ui::vertical_layout

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/ui/include/atlas/ui/panel_layout.hpp#L36)

Natural-height child slots.

## Public Attrib

<a name="structatlas_1_1ui_1_1vertical__layout_1a595a7ffad788bd1bfa7e16102b182585"></a>

### `spacing`

```cpp
float atlas::ui::vertical_layout::spacing = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/ui/include/atlas/ui/panel_layout.hpp#L38)

Finite nonnegative gap between children.

<a name="structatlas_1_1ui_1_1vertical__layout_1a3f8c3b91c46e099fbf71c0762caa7cf4"></a>

### `distribution`

```cpp
stack_distribution atlas::ui::vertical_layout::distribution = stack_distribution::start
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/ui/include/atlas/ui/panel_layout.hpp#L39)

Remaining-space placement.

<a name="structatlas_1_1ui_1_1vertical__layout_1a24b61287a2d4ffe706dc187c0055e5b9"></a>

### `fill`

```cpp
stack_fill atlas::ui::vertical_layout::fill = stack_fill::none
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/ui/include/atlas/ui/panel_layout.hpp#L40)

Explicit growth policy.

<a name="structatlas_1_1ui_1_1vertical__layout_1a9013ad7fd46f466b31124e0adbc8f198"></a>

### `overflow`

```cpp
stack_overflow atlas::ui::vertical_layout::overflow = stack_overflow::allow
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/ui/include/atlas/ui/panel_layout.hpp#L41)

Explicit deficit policy.

## Public Func

<a name="structatlas_1_1ui_1_1vertical__layout_1acf59e521709067b57bff4f9cdb690286"></a>

### `operator==`

```cpp
bool atlas::ui::vertical_layout::operator==(const vertical_layout &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/ui/include/atlas/ui/panel_layout.hpp#L42)

Exact policy equality.

