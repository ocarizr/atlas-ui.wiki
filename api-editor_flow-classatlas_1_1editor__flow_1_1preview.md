# atlas::editor_flow::preview

[Library index](library-editor_flow)

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L33)

Own one independent preview; services and loaders must outlive accepted reads.

## Public Func

<a name="classatlas_1_1editor__flow_1_1preview_1a97b1e61e3d71ae7e5688c157d60a8b76"></a>

### `preview`

```cpp
atlas::editor_flow::preview::preview(const jobs::job_dispatcher &jobs, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L36)

Reuse the application's job pool.

<a name="classatlas_1_1editor__flow_1_1preview_1a66feda7e8c282642e2b2db60296b1e43"></a>

### `~preview`

```cpp
atlas::editor_flow::preview::~preview()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L39)

Cancel candidate reads and shut down owner lifecycle before releasing state.

<a name="classatlas_1_1editor__flow_1_1preview_1a8a5a2c9ba56d85c4c053a70ea830a00f"></a>

### `preview`

```cpp
atlas::editor_flow::preview::preview(const preview &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L40)

Mutable input and Lua domains have one owner.

<a name="classatlas_1_1editor__flow_1_1preview_1ad9ff73eeaa7bb931dccb25b8f720176e"></a>

### `operator=`

```cpp
preview & atlas::editor_flow::preview::operator=(const preview &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L41)

Never alias preview ownership.

<a name="classatlas_1_1editor__flow_1_1preview_1a3b151ba0effb393e0b2c12c724e5a9dd"></a>

### `apply`

```cpp
void atlas::editor_flow::preview::apply(runtime_candidate candidate, ui_content::flow_loader loader, preview_registration registrations={}, std::string entry={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L43)

Preflight all screens privately; failure preserves the last running preview.

<a name="classatlas_1_1editor__flow_1_1preview_1ac4a8e00d1e2f3b99dc3a1bfa9df2732e"></a>

### `cancel`

```cpp
void atlas::editor_flow::preview::cancel()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L45)

Drop only an unapplied replacement and pending runtime navigation.

<a name="classatlas_1_1editor__flow_1_1preview_1a1725b1377e6ef43763ea8099bf31769e"></a>

### `restart`

```cpp
void atlas::editor_flow::preview::restart()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L46)

Reconstruct the last applied snapshot, independent of current edits.

<a name="classatlas_1_1editor__flow_1_1preview_1a1e270d8ff87904287e33ab505a39f4d2"></a>

### `stop`

```cpp
void atlas::editor_flow::preview::stop()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L47)

Cancel and retire active views; no source document is modified.

<a name="classatlas_1_1editor__flow_1_1preview_1a46d1106fceec939977e68fdf45206578"></a>

### `frame`

```cpp
std::vector< ui::paint_quad > atlas::editor_flow::preview::frame(ui::layout_rect bounds, std::span< const ui::input_event > events={}, const ui_content::flow_frame_options &options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L50)

Poll, synchronize and process real/replayed input through the shared viewport.

<a name="classatlas_1_1editor__flow_1_1preview_1a2fcf9623b53c6241e4e8fc9ae0b93e7c"></a>

### `request`

```cpp
bool atlas::editor_flow::preview::request(std::string_view route)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L52)

Explicit diagnostic traversal action.

<a name="classatlas_1_1editor__flow_1_1preview_1a847aeb9cedf61b020cd86f41fa2bf8f9"></a>

### `running`

```cpp
bool atlas::editor_flow::preview::running() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L53)

A complete preview has been installed.

<a name="classatlas_1_1editor__flow_1_1preview_1a1a26e3a3b1497a4f01a39187a2dba40d"></a>

### `applying`

```cpp
bool atlas::editor_flow::preview::applying() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L54)

A private replacement is still being validated.

<a name="classatlas_1_1editor__flow_1_1preview_1a90ef95acfe1d1d14179aebd6b2675513"></a>

### `diagnostic`

```cpp
std::string_view atlas::editor_flow::preview::diagnostic() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L55)

Last apply/runtime error or status.

<a name="classatlas_1_1editor__flow_1_1preview_1a4c7637c550ac2d63ed8e182b877bb66a"></a>

### `status`

```cpp
ui_content::flow_status atlas::editor_flow::preview::status() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L56)

Last runtime synchronization outcome.

<a name="classatlas_1_1editor__flow_1_1preview_1a4dc188ca242cca7e5b63ba88078b4fdf"></a>

### `active_route`

```cpp
std::string_view atlas::editor_flow::preview::active_route() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L57)

Last route admitted for evaluation.

<a name="classatlas_1_1editor__flow_1_1preview_1a8ed3fbc2f23f943496cbb80f496ffd3c"></a>

### `presentation`

```cpp
std::vector< preview_screen > atlas::editor_flow::preview::presentation() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L58)

Owned active-layer summary.

<a name="classatlas_1_1editor__flow_1_1preview_1ab65e41fa2721926a9554a97139185c82"></a>

### `history`

```cpp
std::vector< std::pair< std::string, std::vector< std::string > > > atlas::editor_flow::preview::history() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L60)

Copy lightweight region histories without retaining retired views.

<a name="classatlas_1_1editor__flow_1_1preview_1a48708c5856a17a6b41d9856c76e532db"></a>

### `conditions`

```cpp
std::vector< std::pair< std::string, bool > > atlas::editor_flow::preview::conditions() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L62)

Bounded results.

<a name="classatlas_1_1editor__flow_1_1preview_1adcf989c57f0fb47fecc666ae20e3c9f1"></a>

### `plan`

```cpp
traversal_plan atlas::editor_flow::preview::plan(std::string_view from, std::string_view to) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L64)

Plan a structural path and identify routes requiring actual predicate evaluation.

<a name="classatlas_1_1editor__flow_1_1preview_1a78baa1505e5325a86a1fbf61eda7e32b"></a>

### `routes`

```cpp
std::vector< std::string > atlas::editor_flow::preview::routes() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L65)

Applied diagnostic route choices.

