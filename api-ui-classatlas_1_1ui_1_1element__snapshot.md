# atlas::ui::element_snapshot

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/ui/include/atlas/ui/element_snapshot.hpp#L19)

Safe const reads after synchronized publication; does not retain a mutable tree.

## Public Func

<a name="classatlas_1_1ui_1_1element__snapshot_1a2027e123a7a93e24538d329418b65270"></a>

### `element_snapshot`

```cpp
atlas::ui::element_snapshot::element_snapshot()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/ui/include/atlas/ui/element_snapshot.hpp#L22)

Empty identity-zero snapshot.

<a name="classatlas_1_1ui_1_1element__snapshot_1a7ebd9162fc3b46506e945a35ca43e7bf"></a>

### `session`

```cpp
std::uint64_t atlas::ui::element_snapshot::session() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/ui/include/atlas/ui/element_snapshot.hpp#L23)

Capture session, or zero for empty/moved-from.

<a name="classatlas_1_1ui_1_1element__snapshot_1adff1b57fd3e754857a927893f18f1fe8"></a>

### `elements`

```cpp
std::span< const element_record > atlas::ui::element_snapshot::elements() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/ui/include/atlas/ui/element_snapshot.hpp#L24)

Ascending live slot order.

<a name="classatlas_1_1ui_1_1element__snapshot_1a4bc5aa4b62d2c510959705b1ff90edcd"></a>

### `revision`

```cpp
std::uint64_t atlas::ui::element_snapshot::revision() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/ui/include/atlas/ui/element_snapshot.hpp#L25)

Geometry-input revision, independent of paint.

<a name="classatlas_1_1ui_1_1element__snapshot_1a2515bc2d471a54a5b70e6f0ea59533ce"></a>

### `viewport`

```cpp
layout_rect atlas::ui::element_snapshot::viewport() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/ui/include/atlas/ui/element_snapshot.hpp#L26)

Available logical root rectangle.

<a name="classatlas_1_1ui_1_1element__snapshot_1ada963d231ee616ad05ffdcbf0c9ce4b2"></a>

### `canvas_slots`

```cpp
std::span< const canvas_slot_record > atlas::ui::element_snapshot::canvas_slots() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/ui/include/atlas/ui/element_snapshot.hpp#L28)

Explicit sparse overrides.

<a name="classatlas_1_1ui_1_1element__snapshot_1a71a60caaabd6da1da102a1e826885dd7"></a>

### `stack_slots`

```cpp
std::span< const stack_slot_record > atlas::ui::element_snapshot::stack_slots() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/ui/include/atlas/ui/element_snapshot.hpp#L30)

Sparse overrides, ordered by live slot.

<a name="classatlas_1_1ui_1_1element__snapshot_1a5637432b0cd257b38403d9be9d8c4862"></a>

### `grid_slots`

```cpp
std::span< const grid_slot_record > atlas::ui::element_snapshot::grid_slots() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/ui/include/atlas/ui/element_snapshot.hpp#L31)

Sparse authored grid cells.

<a name="classatlas_1_1ui_1_1element__snapshot_1a0785c28e6c7daa24aaa4f8824091330a"></a>

### `boundaries`

```cpp
std::span< const boundary_record > atlas::ui::element_snapshot::boundaries() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/ui/include/atlas/ui/element_snapshot.hpp#L32)

Sparse directed dependencies.

<a name="classatlas_1_1ui_1_1element__snapshot_1aa4e5f46b0a5fb00c88af162ba9e28ce4"></a>

### `scrollbars`

```cpp
std::span< const scrollbar_record > atlas::ui::element_snapshot::scrollbars() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/ui/include/atlas/ui/element_snapshot.hpp#L33)

Sparse chrome links.

