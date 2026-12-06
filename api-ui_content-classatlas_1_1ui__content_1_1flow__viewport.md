# atlas::ui_content::flow_viewport

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/c8d1bb0ef29c8d8b289082988c735e325455c6a5/libs/ui_content/include/atlas/ui_content/flow_viewport.hpp#L23)

Owner-only presentation adapter; the manager and shared engines outlive this object.

## Public Func

<a name="classatlas_1_1ui__content_1_1flow__viewport_1a4d390ef2e46d8ea64522354be0b9639f"></a>

### `flow_viewport`

```cpp
atlas::ui_content::flow_viewport::flow_viewport(flow_manager &flow, ui::layout_engine &layout, ui::paint_engine &paint, diagnostics::services sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c8d1bb0ef29c8d8b289082988c735e325455c6a5/libs/ui_content/include/atlas/ui_content/flow_viewport.hpp#L26)

Borrow application-owned services.

<a name="classatlas_1_1ui__content_1_1flow__viewport_1a38ae9677ea7c78a2aab594974eca9ae2"></a>

### `~flow_viewport`

```cpp
atlas::ui_content::flow_viewport::~flow_viewport()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c8d1bb0ef29c8d8b289082988c735e325455c6a5/libs/ui_content/include/atlas/ui_content/flow_viewport.hpp#L28)

Release immutable geometry on its owner.

<a name="classatlas_1_1ui__content_1_1flow__viewport_1a7418cef1406a3ae3a619aff57489c874"></a>

### `frame`

```cpp
std::vector< ui::paint_quad > atlas::ui_content::flow_viewport::frame(std::uint64_t frame, ui::layout_rect bounds, std::span< const ui::input_event > events={}, const flow_frame_options &options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c8d1bb0ef29c8d8b289082988c735e325455c6a5/libs/ui_content/include/atlas/ui_content/flow_viewport.hpp#L30)

Arrange nested hosts, route real/replayed input, close phases, then paint in order.

<a name="classatlas_1_1ui__content_1_1flow__viewport_1a1360592a6c239ac1655efcae42aaf9e5"></a>

### `flow_viewport`

```cpp
atlas::ui_content::flow_viewport::flow_viewport(const flow_viewport &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c8d1bb0ef29c8d8b289082988c735e325455c6a5/libs/ui_content/include/atlas/ui_content/flow_viewport.hpp#L33)

Input capture belongs to one coordinator.

<a name="classatlas_1_1ui__content_1_1flow__viewport_1a3908e6aabfb5b67495f724497db3371f"></a>

### `operator=`

```cpp
flow_viewport & atlas::ui_content::flow_viewport::operator=(const flow_viewport &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c8d1bb0ef29c8d8b289082988c735e325455c6a5/libs/ui_content/include/atlas/ui_content/flow_viewport.hpp#L34)

Never share mutable routing state.

