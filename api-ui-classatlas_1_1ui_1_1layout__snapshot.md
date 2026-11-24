# atlas::ui::layout_snapshot

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/ui/include/atlas/ui/layout_snapshot.hpp#L18)

Owned result; other threads require synchronized publication before const reads.

## Public Func

<a name="classatlas_1_1ui_1_1layout__snapshot_1a463bbf403d7e9f6441b993e162a25770"></a>

### `layout_snapshot`

```cpp
atlas::ui::layout_snapshot::layout_snapshot()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/ui/include/atlas/ui/layout_snapshot.hpp#L21)

Empty session/revision-zero result.

<a name="classatlas_1_1ui_1_1layout__snapshot_1ae8485b710971f5db5fe832beb149051e"></a>

### `session`

```cpp
std::uint64_t atlas::ui::layout_snapshot::session() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/ui/include/atlas/ui/layout_snapshot.hpp#L22)

Captured tree identity.

<a name="classatlas_1_1ui_1_1layout__snapshot_1a75ca32cbef521b5c01715f7e020993b9"></a>

### `revision`

```cpp
std::uint64_t atlas::ui::layout_snapshot::revision() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/ui/include/atlas/ui/layout_snapshot.hpp#L23)

Captured geometry-input revision.

<a name="classatlas_1_1ui_1_1layout__snapshot_1a596e78a1f6fd5cd21e9a8bad67320a8f"></a>

### `viewport`

```cpp
layout_rect atlas::ui::layout_snapshot::viewport() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/ui/include/atlas/ui/layout_snapshot.hpp#L24)

Captured logical viewport.

<a name="classatlas_1_1ui_1_1layout__snapshot_1abf207e7d2cc395a4f8047963ad95ad99"></a>

### `items`

```cpp
std::span< const layout_item > atlas::ui::layout_snapshot::items() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/ui/include/atlas/ui/layout_snapshot.hpp#L25)

Ascending live slot order.

<a name="classatlas_1_1ui_1_1layout__snapshot_1ab25a7845898a82f1403cb7de7d5e2291"></a>

### `scrolls`

```cpp
std::span< const scroll_item > atlas::ui::layout_snapshot::scrolls() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/ui/include/atlas/ui/layout_snapshot.hpp#L26)

Sparse scroll-owner metadata.

<a name="classatlas_1_1ui_1_1layout__snapshot_1ae412a7f7fd773cf4585a09f7c299dc20"></a>

### `find_scroll`

```cpp
std::optional< scroll_geometry > atlas::ui::layout_snapshot::find_scroll(element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/ui/include/atlas/ui/layout_snapshot.hpp#L28)

Reject stale, foreign or non-scroll identities.

<a name="classatlas_1_1ui_1_1layout__snapshot_1aab7360da3fa74e45a3cd17dd6bc5c417"></a>

### `scrollbars`

```cpp
std::span< const scrollbar_item > atlas::ui::layout_snapshot::scrollbars() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/ui/include/atlas/ui/layout_snapshot.hpp#L29)

Sparse derived track/thumbs.

<a name="classatlas_1_1ui_1_1layout__snapshot_1a54d4f0550dfb36403888dd06d09f5ff4"></a>

### `find_scrollbar`

```cpp
std::optional< scrollbar_geometry > atlas::ui::layout_snapshot::find_scrollbar(element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/ui/include/atlas/ui/layout_snapshot.hpp#L31)

Exact chrome identity.

<a name="classatlas_1_1ui_1_1layout__snapshot_1a727924a81178901fd104ced14aa3d1ef"></a>

### `find`

```cpp
std::optional< layout_geometry > atlas::ui::layout_snapshot::find(element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/ui/include/atlas/ui/layout_snapshot.hpp#L33)

Reject stale/foreign identities.

