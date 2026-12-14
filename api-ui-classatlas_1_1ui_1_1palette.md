# atlas::ui::palette

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/palette.hpp#L39)

Validated immutable snapshot; safe to retain on readers without a context lock.

## Public Static Func

<a name="classatlas_1_1ui_1_1palette_1ace1f398ffd7b9eadd2ddfaf61f4313e0"></a>

### `compile`

```cpp
static std::shared_ptr< const palette > atlas::ui::palette::compile(palette_definition source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/palette.hpp#L43)

Reject duplicates, nonfinite values and limits.

## Public Func

<a name="classatlas_1_1ui_1_1palette_1aa41d841fcf3e898f0fce5dbfb6876785"></a>

### `find`

```cpp
palette_slot atlas::ui::palette::find(std::string_view key) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/palette.hpp#L44)

Resolve once or throw.

<a name="classatlas_1_1ui_1_1palette_1a478f46f1e6e47626b11613b3a2dda3f8"></a>

### `color`

```cpp
const rgba & atlas::ui::palette::color(palette_slot slot) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/palette.hpp#L45)

Checked constant-time lookup.

<a name="classatlas_1_1ui_1_1palette_1abb1e4aa6e420b0b3f0a54ecad7e5957e"></a>

### `definition`

```cpp
const palette_definition & atlas::ui::palette::definition() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/palette.hpp#L46)

Sorted native data.

<a name="classatlas_1_1ui_1_1palette_1a28570940bfa84f8b1d8942a3eb5fd292"></a>

### `compatible`

```cpp
bool atlas::ui::palette::compatible(const palette &other) const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/palette.hpp#L47)

Exact name/key set.

