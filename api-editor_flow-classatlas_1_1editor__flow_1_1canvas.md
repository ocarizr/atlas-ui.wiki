# atlas::editor_flow::canvas

[Library index](library-editor_flow)

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/editor_flow/include/atlas/editor_flow/canvas.hpp#L33)

Persistent Atlas input registrations survive repaint and viewport changes.

## Public Func

<a name="classatlas_1_1editor__flow_1_1canvas_1a4c92e8136b57977adeba3576c3f5ddd4"></a>

### `canvas`

```cpp
atlas::editor_flow::canvas::canvas(workspace &tool, diagnostics::services sinks={}, std::shared_ptr< std::pmr::memory_resource > memory={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/editor_flow/include/atlas/editor_flow/canvas.hpp#L36)

Borrow one history tool.

<a name="classatlas_1_1editor__flow_1_1canvas_1a55078fea8934e58960e58b68bb0a8552"></a>

### `~canvas`

```cpp
atlas::editor_flow::canvas::~canvas()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/editor_flow/include/atlas/editor_flow/canvas.hpp#L39)

Release handlers before the borrowed workspace.

<a name="classatlas_1_1editor__flow_1_1canvas_1ae5de429af5c73b804822d7506a71b9bf"></a>

### `canvas`

```cpp
atlas::editor_flow::canvas::canvas(const canvas &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/editor_flow/include/atlas/editor_flow/canvas.hpp#L40)

Unique capture owner.

<a name="classatlas_1_1editor__flow_1_1canvas_1a9c3475c8bc18124d6c34c836fc2c4838"></a>

### `operator=`

```cpp
canvas & atlas::editor_flow::canvas::operator=(const canvas &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/editor_flow/include/atlas/editor_flow/canvas.hpp#L41)

No shared mutable input state.

<a name="classatlas_1_1editor__flow_1_1canvas_1a9059a21f5589ec84a1b825d4fe3ace2e"></a>

### `arrange`

```cpp
ui::paint_snapshot atlas::editor_flow::canvas::arrange(ui::layout_rect bounds, ui::layout_engine &layout, ui::paint_engine &paint, const canvas_colors &colors={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/editor_flow/include/atlas/editor_flow/canvas.hpp#L43)

Repaint using the host layout and paint services.

<a name="classatlas_1_1editor__flow_1_1canvas_1a121566887e8f2bfd8ca7cf7b5b7bca46"></a>

### `process`

```cpp
bool atlas::editor_flow::canvas::process(std::span< const ui::input_event > events, bool extend=false, bool pan=false)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/editor_flow/include/atlas/editor_flow/canvas.hpp#L47)

Dispatch then apply gesture commands outside Atlas callbacks.

<a name="classatlas_1_1editor__flow_1_1canvas_1af789ddebf3a5148320db96c839851640"></a>

### `labels`

```cpp
std::span< const canvas_label > atlas::editor_flow::canvas::labels() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/editor_flow/include/atlas/editor_flow/canvas.hpp#L49)

Current clipped labels.

<a name="classatlas_1_1editor__flow_1_1canvas_1a42a185db638373685481c38731df5939"></a>

### `cancel_gesture`

```cpp
void atlas::editor_flow::canvas::cancel_gesture()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/editor_flow/include/atlas/editor_flow/canvas.hpp#L50)

Retire a captured edit on Escape or workspace deactivation.

