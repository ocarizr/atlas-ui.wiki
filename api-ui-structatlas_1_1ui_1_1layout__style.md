# atlas::ui::layout_style

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/0d725ebdbd9158ac5a16b3b0fac4ac72e5649329/libs/ui/include/atlas/ui/layout_types.hpp#L65)

Geometry-affecting properties; width/height requests remain in command state.

## Public Attrib

<a name="structatlas_1_1ui_1_1layout__style_1a0b1a59eeb8305983eb38ddfccda99efb"></a>

### `intrinsic`

```cpp
layout_extent atlas::ui::layout_style::intrinsic {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0d725ebdbd9158ac5a16b3b0fac4ac72e5649329/libs/ui/include/atlas/ui/layout_types.hpp#L67)

Minimum natural content hint before padding and constraints.

<a name="structatlas_1_1ui_1_1layout__style_1a97dcfeed3b9443f4cc29c5841b8536a7"></a>

### `padding`

```cpp
layout_insets atlas::ui::layout_style::padding {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0d725ebdbd9158ac5a16b3b0fac4ac72e5649329/libs/ui/include/atlas/ui/layout_types.hpp#L68)

Inside-border content insets.

<a name="structatlas_1_1ui_1_1layout__style_1a1fdb81ace674df0384c478316d0969d7"></a>

### `margin`

```cpp
layout_insets atlas::ui::layout_style::margin {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0d725ebdbd9158ac5a16b3b0fac4ac72e5649329/libs/ui/include/atlas/ui/layout_types.hpp#L69)

Outside-border space within a parent slot.

<a name="structatlas_1_1ui_1_1layout__style_1ad67bad3f2228d22ac641656568e7fd36"></a>

### `constraints`

```cpp
layout_constraints atlas::ui::layout_style::constraints {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0d725ebdbd9158ac5a16b3b0fac4ac72e5649329/libs/ui/include/atlas/ui/layout_types.hpp#L70)

Bounds on border size.

<a name="structatlas_1_1ui_1_1layout__style_1a54a2e45672bafd376aa299555155ad04"></a>

### `horizontal`

```cpp
layout_alignment atlas::ui::layout_style::horizontal = layout_alignment::stretch
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0d725ebdbd9158ac5a16b3b0fac4ac72e5649329/libs/ui/include/atlas/ui/layout_types.hpp#L71)

Own horizontal alignment.

<a name="structatlas_1_1ui_1_1layout__style_1ae23a268c0150cb781d9dfb235f1449af"></a>

### `vertical`

```cpp
layout_alignment atlas::ui::layout_style::vertical = layout_alignment::stretch
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0d725ebdbd9158ac5a16b3b0fac4ac72e5649329/libs/ui/include/atlas/ui/layout_types.hpp#L72)

Own vertical alignment.

## Public Func

<a name="structatlas_1_1ui_1_1layout__style_1a67cca76880e067d2f9a29d52d7315f68"></a>

### `operator==`

```cpp
bool atlas::ui::layout_style::operator==(const layout_style &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0d725ebdbd9158ac5a16b3b0fac4ac72e5649329/libs/ui/include/atlas/ui/layout_types.hpp#L73)

Exact cache input comparison.

