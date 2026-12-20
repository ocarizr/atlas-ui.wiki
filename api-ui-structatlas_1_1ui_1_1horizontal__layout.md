# atlas::ui::horizontal_layout

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui/include/atlas/ui/panel_layout.hpp#L38)

Natural-width child slots.

## Public Attrib

<a name="structatlas_1_1ui_1_1horizontal__layout_1a00964e9b7587863fbbbf1d6c8a82ae94"></a>

### `spacing`

```cpp
float atlas::ui::horizontal_layout::spacing = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui/include/atlas/ui/panel_layout.hpp#L40)

Finite nonnegative gap between children.

<a name="structatlas_1_1ui_1_1horizontal__layout_1a17c3953e129bcb597125ea46d496d8c1"></a>

### `distribution`

```cpp
stack_distribution atlas::ui::horizontal_layout::distribution = stack_distribution::start
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui/include/atlas/ui/panel_layout.hpp#L41)

Remaining-space placement.

<a name="structatlas_1_1ui_1_1horizontal__layout_1a68e2b80d6da6faee621143cc6f4f1992"></a>

### `fill`

```cpp
stack_fill atlas::ui::horizontal_layout::fill = stack_fill::none
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui/include/atlas/ui/panel_layout.hpp#L42)

Explicit growth policy.

<a name="structatlas_1_1ui_1_1horizontal__layout_1a8509170f28a1ec94cc40a3e564513405"></a>

### `overflow`

```cpp
stack_overflow atlas::ui::horizontal_layout::overflow = stack_overflow::allow
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui/include/atlas/ui/panel_layout.hpp#L43)

Explicit deficit policy.

## Public Func

<a name="structatlas_1_1ui_1_1horizontal__layout_1a5c4359043332d35d85998bda259ea914"></a>

### `operator==`

```cpp
bool atlas::ui::horizontal_layout::operator==(const horizontal_layout &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui/include/atlas/ui/panel_layout.hpp#L44)

Exact policy equality.

