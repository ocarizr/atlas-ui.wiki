# atlas::ui::element_snapshot

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/92946b9b79da8f9f1a6ef88c16ccee9ad8204fa2/libs/ui/include/atlas/ui/element_snapshot.hpp#L16)

Safe const reads after synchronized publication; does not retain a mutable tree.

## Public Func

<a name="classatlas_1_1ui_1_1element__snapshot_1a2027e123a7a93e24538d329418b65270"></a>

### `element_snapshot`

```cpp
atlas::ui::element_snapshot::element_snapshot()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/92946b9b79da8f9f1a6ef88c16ccee9ad8204fa2/libs/ui/include/atlas/ui/element_snapshot.hpp#L19)

Empty identity-zero snapshot.

<a name="classatlas_1_1ui_1_1element__snapshot_1a7ebd9162fc3b46506e945a35ca43e7bf"></a>

### `session`

```cpp
std::uint64_t atlas::ui::element_snapshot::session() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/92946b9b79da8f9f1a6ef88c16ccee9ad8204fa2/libs/ui/include/atlas/ui/element_snapshot.hpp#L20)

Capture session, or zero for empty/moved-from.

<a name="classatlas_1_1ui_1_1element__snapshot_1adff1b57fd3e754857a927893f18f1fe8"></a>

### `elements`

```cpp
std::span< const element_record > atlas::ui::element_snapshot::elements() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/92946b9b79da8f9f1a6ef88c16ccee9ad8204fa2/libs/ui/include/atlas/ui/element_snapshot.hpp#L21)

Ascending live slot order.

<a name="classatlas_1_1ui_1_1element__snapshot_1a4bc5aa4b62d2c510959705b1ff90edcd"></a>

### `revision`

```cpp
std::uint64_t atlas::ui::element_snapshot::revision() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/92946b9b79da8f9f1a6ef88c16ccee9ad8204fa2/libs/ui/include/atlas/ui/element_snapshot.hpp#L22)

Geometry-input revision, independent of paint.

<a name="classatlas_1_1ui_1_1element__snapshot_1a2515bc2d471a54a5b70e6f0ea59533ce"></a>

### `viewport`

```cpp
layout_rect atlas::ui::element_snapshot::viewport() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/92946b9b79da8f9f1a6ef88c16ccee9ad8204fa2/libs/ui/include/atlas/ui/element_snapshot.hpp#L23)

Available logical root rectangle.

