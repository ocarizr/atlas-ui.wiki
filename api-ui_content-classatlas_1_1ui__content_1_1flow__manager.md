# atlas::ui_content::flow_manager

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/flow.hpp#L157)

Own independent viewport navigation and publish complete owner-thread transitions.

## Public Func

<a name="classatlas_1_1ui__content_1_1flow__manager_1a89a8ba3bfc7f7f75ac7768c859ada2eb"></a>

### `flow_manager`

```cpp
atlas::ui_content::flow_manager::flow_manager(flow_document graph, flow_loader loader, diagnostics::services sinks={}, flow_guard_evaluator guards={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/flow.hpp#L160)

One owner per viewport.

<a name="classatlas_1_1ui__content_1_1flow__manager_1a6adcbdd7670098f33f993ddd6376590c"></a>

### `~flow_manager`

```cpp
atlas::ui_content::flow_manager::~flow_manager()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/flow.hpp#L162)

Cancel pending work and release compositions on the owner.

<a name="classatlas_1_1ui__content_1_1flow__manager_1a240af9b8965ec6f451dac81c58b1e74c"></a>

### `flow_manager`

```cpp
atlas::ui_content::flow_manager::flow_manager(const flow_manager &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/flow.hpp#L163)

Mutable history has a single owner.

<a name="classatlas_1_1ui__content_1_1flow__manager_1a8b56905572001b9acd6ca0ff997bf638"></a>

### `operator=`

```cpp
flow_manager & atlas::ui_content::flow_manager::operator=(const flow_manager &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/flow.hpp#L164)

Own independent menu state.

<a name="classatlas_1_1ui__content_1_1flow__manager_1ab6e19a2c9460fb64810f1033258e848c"></a>

### `start`

```cpp
void atlas::ui_content::flow_manager::start(std::string_view entry={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/flow.hpp#L166)

Queue authored entry, or seed a private session at a selected screen and its owners.

<a name="classatlas_1_1ui__content_1_1flow__manager_1aeb921b8587b5a43d8d1a20033b492fc0"></a>

### `request`

```cpp
bool atlas::ui_content::flow_manager::request(std::string_view transition)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/flow.hpp#L167)

Queue one named action.

<a name="classatlas_1_1ui__content_1_1flow__manager_1a850bc4bfe72bf6dc7b51c37fd4088a15"></a>

### `exit_menu`

```cpp
bool atlas::ui_content::flow_manager::exit_menu(std::string_view source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/flow.hpp#L169)

Queue a history return scoped to the active source's owning menu.

<a name="classatlas_1_1ui__content_1_1flow__manager_1a91633d7ebd5bafa81de9125a9666d216"></a>

### `close_popup`

```cpp
bool atlas::ui_content::flow_manager::close_popup(std::string_view source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/flow.hpp#L171)

Queue explicit closing of the active popup without a destination edge.

<a name="classatlas_1_1ui__content_1_1flow__manager_1ab3e0e1e7e343fd69b1f198e45d82b114"></a>

### `set_parameter`

```cpp
void atlas::ui_content::flow_manager::set_parameter(std::string_view name, mvvm::value value)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/flow.hpp#L172)

Update a typed guard value.

<a name="classatlas_1_1ui__content_1_1flow__manager_1a670841f5652ab1915784e730ce748121"></a>

### `cancel`

```cpp
void atlas::ui_content::flow_manager::cancel()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/flow.hpp#L173)

Drop candidate generations and preserve the published state.

<a name="classatlas_1_1ui__content_1_1flow__manager_1a28675a7f2a8ba663fd76504e5f6e4954"></a>

### `advance`

```cpp
flow_status atlas::ui_content::flow_manager::advance(std::uint64_t frame)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/flow.hpp#L174)

Poll and publish between frames.

<a name="classatlas_1_1ui__content_1_1flow__manager_1a6896b85ca3191c0e4768a2bd78bb8ca8"></a>

### `failure`

```cpp
std::exception_ptr atlas::ui_content::flow_manager::failure() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/flow.hpp#L175)

Last load or lifecycle failure.

<a name="classatlas_1_1ui__content_1_1flow__manager_1a98a274f7f10fef589da5b9bc73497f64"></a>

### `presentation`

```cpp
std::vector< flow_presentation > atlas::ui_content::flow_manager::presentation() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/flow.hpp#L176)

Ordered live views.

<a name="classatlas_1_1ui__content_1_1flow__manager_1a23271387ccf75ef2a4fb988ab16644f3"></a>

### `history`

```cpp
std::vector< std::pair< std::string, std::vector< std::string > > > atlas::ui_content::flow_manager::history() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/flow.hpp#L178)

Copy lightweight region/history identities, oldest first, without exposing views.

<a name="classatlas_1_1ui__content_1_1flow__manager_1ac60e0d3d276a44f2d30a31547b50c829"></a>

### `restore_focus`

```cpp
void atlas::ui_content::flow_manager::restore_focus(instance &view)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/flow.hpp#L179)

Call after the view's first input begin-frame.

<a name="classatlas_1_1ui__content_1_1flow__manager_1a96ef9cc1b9ad7ca9bc96bad45aa75c4a"></a>

### `shutdown`

```cpp
void atlas::ui_content::flow_manager::shutdown(std::uint64_t frame)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_content/include/atlas/ui_content/flow.hpp#L180)

Cancel, retire active views and close the manager.

