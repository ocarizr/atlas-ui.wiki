# atlas::ui::paint_snapshot

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui/include/atlas/ui/paint_engine.hpp#L57)

Safe const reads after synchronized publication; no live tree or GPU ownership.

## Public Func

<a name="classatlas_1_1ui_1_1paint__snapshot_1ad9365963bba1dbae951f878863fd812e"></a>

### `paint_snapshot`

```cpp
atlas::ui::paint_snapshot::paint_snapshot()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui/include/atlas/ui/paint_engine.hpp#L60)

Empty packet with no source identity.

<a name="classatlas_1_1ui_1_1paint__snapshot_1a244281f7fd7769ce0218e1a13ed6b789"></a>

### `session`

```cpp
std::uint64_t atlas::ui::paint_snapshot::session() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui/include/atlas/ui/paint_engine.hpp#L61)

Source session or zero.

<a name="classatlas_1_1ui_1_1paint__snapshot_1a81ddec3bfc20aa709ef2f0c69bc4e231"></a>

### `revision`

```cpp
std::uint64_t atlas::ui::paint_snapshot::revision() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui/include/atlas/ui/paint_engine.hpp#L62)

Geometry revision; not an appearance revision.

<a name="classatlas_1_1ui_1_1paint__snapshot_1a661a7396ed7fd16575e0cf00964691cf"></a>

### `viewport`

```cpp
layout_rect atlas::ui::paint_snapshot::viewport() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui/include/atlas/ui/paint_engine.hpp#L63)

Logical viewport used for clipping and projection.

<a name="classatlas_1_1ui_1_1paint__snapshot_1a584b4d3068130c7956a19ac4d52bf531"></a>

### `quads`

```cpp
std::span< const paint_quad > atlas::ui::paint_snapshot::quads() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui/include/atlas/ui/paint_engine.hpp#L64)

Stable immutable painter-order values.

