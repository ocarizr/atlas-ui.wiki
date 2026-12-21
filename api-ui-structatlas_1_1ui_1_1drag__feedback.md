# atlas::ui::drag_feedback

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui/include/atlas/ui/drag_drop.hpp#L118)

Cheap feedback for application painting/cursors; it does not invalidate layout.

## Public Attrib

<a name="structatlas_1_1ui_1_1drag__feedback_1a445c9c4a6e3abd74a5084700d2a48f93"></a>

### `phase`

```cpp
drag_phase atlas::ui::drag_feedback::phase = drag_phase::idle
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui/include/atlas/ui/drag_drop.hpp#L120)

Current interaction state.

<a name="structatlas_1_1ui_1_1drag__feedback_1afecf908deb609e040e7da35ed570e887"></a>

### `position`

```cpp
layout_point atlas::ui::drag_feedback::position {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui/include/atlas/ui/drag_drop.hpp#L121)

Logical window position.

<a name="structatlas_1_1ui_1_1drag__feedback_1ad203b4c60963fdfca0031a8d89476ee2"></a>

### `source`

```cpp
element_handle atlas::ui::drag_feedback::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui/include/atlas/ui/drag_drop.hpp#L122)

Empty while idle.

<a name="structatlas_1_1ui_1_1drag__feedback_1a5bca55c812c3d4bfd2eda147e0adf245"></a>

### `target`

```cpp
element_handle atlas::ui::drag_feedback::target
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui/include/atlas/ui/drag_drop.hpp#L123)

Empty if no accepted destination.

<a name="structatlas_1_1ui_1_1drag__feedback_1a463161d32e677fab8b3f0d13de0c60ec"></a>

### `operation`

```cpp
drag_operation atlas::ui::drag_feedback::operation = drag_operation::none
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui/include/atlas/ui/drag_drop.hpp#L124)

Copy/move or rejected feedback.

<a name="structatlas_1_1ui_1_1drag__feedback_1a2a411b1d3f32fe5b84d4bac0b9a1fc3b"></a>

### `keyboard`

```cpp
bool atlas::ui::drag_feedback::keyboard = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui/include/atlas/ui/drag_drop.hpp#L125)

Lift/target/confirm alternative to pointer dragging.

<a name="structatlas_1_1ui_1_1drag__feedback_1a3a825ac2cba30a2868996e8c80bf636d"></a>

### `candidate`

```cpp
element_handle atlas::ui::drag_feedback::candidate {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui/include/atlas/ui/drag_drop.hpp#L126)

Frontmost relevant target, even upon policy rejection.

