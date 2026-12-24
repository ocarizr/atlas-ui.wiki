# atlas::editor_flow::workspace

[Library index](library-editor_flow)

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L19)

Reusable tool state borrows a history owner; cheap gestures never spawn CPU jobs.

## Public Func

<a name="classatlas_1_1editor__flow_1_1workspace_1a8dfbde8a16489a06dae78e91866a7f05"></a>

### `workspace`

```cpp
atlas::editor_flow::workspace::workspace(session &owner, const std::string &identity_scope={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L23)

Borrow one session and optionally inject a deterministic identity scope.

<a name="classatlas_1_1editor__flow_1_1workspace_1ad23f879e1460639dc6e9c1184e12f0b8"></a>

### `edit`

```cpp
session & atlas::editor_flow::workspace::edit() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L24)

Enforce the session's thread affinity.

<a name="classatlas_1_1editor__flow_1_1workspace_1a3c05945171401389fa4f6247ab133d54"></a>

### `select`

```cpp
void atlas::editor_flow::workspace::select(item_ref item, bool extend=false)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L25)

Transient bounded multi-selection.

<a name="classatlas_1_1editor__flow_1_1workspace_1a4c59e6d2939613093765e106c53e24ca"></a>

### `selection`

```cpp
std::vector< item_ref > atlas::editor_flow::workspace::selection() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L26)

Prune removed items after undo.

<a name="classatlas_1_1editor__flow_1_1workspace_1aec630d2356d54b2d7cbaae707e0f8ba6"></a>

### `position`

```cpp
point atlas::editor_flow::workspace::position(const item_ref &item) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L27)

Include uncommitted drag delta.

<a name="classatlas_1_1editor__flow_1_1workspace_1a6e1497a5bec997e009d26267ef3b4477"></a>

### `begin_move`

```cpp
void atlas::editor_flow::workspace::begin_move()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L28)

Capture selected layout and exact authored revision.

<a name="classatlas_1_1editor__flow_1_1workspace_1ab9ff7241ab957d6ff3ec84f44fad275d"></a>

### `move_by`

```cpp
void atlas::editor_flow::workspace::move_by(point delta)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L29)

Replace graph-space displacement from gesture origin.

<a name="classatlas_1_1editor__flow_1_1workspace_1a3646b82367bb724d5b32a819caf35b48"></a>

### `end_move`

```cpp
void atlas::editor_flow::workspace::end_move(bool cancel=false)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L30)

One revision on release, none on cancel.

<a name="classatlas_1_1editor__flow_1_1workspace_1a7c1d32568580282f83c6e7929cf4664c"></a>

### `pan`

```cpp
void atlas::editor_flow::workspace::pan(point delta)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L31)

View-only movement does not dirty the document.

<a name="classatlas_1_1editor__flow_1_1workspace_1a68e5144084ccff534eacdf383a723a79"></a>

### `zoom_at`

```cpp
void atlas::editor_flow::workspace::zoom_at(double factor, point anchor)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L32)

Keep the anchor's graph coordinate fixed.

<a name="classatlas_1_1editor__flow_1_1workspace_1a826b47d11dd55fa4c2a60f316a19b58e"></a>

### `fit`

```cpp
void atlas::editor_flow::workspace::fit(point viewport)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L33)

Center screen geometry without an edit.

<a name="classatlas_1_1editor__flow_1_1workspace_1a7c9f029db331715a2c8b133f849187db"></a>

### `to_graph`

```cpp
point atlas::editor_flow::workspace::to_graph(point view) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L34)

Inverse view transform.

<a name="classatlas_1_1editor__flow_1_1workspace_1a1a9c812fe64ba03b0d20b38f2ed198c5"></a>

### `to_view`

```cpp
point atlas::editor_flow::workspace::to_view(point graph) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L35)

Forward view transform.

<a name="classatlas_1_1editor__flow_1_1workspace_1a3ecbed9fa5be49386243fc07989ded62"></a>

### `zoom`

```cpp
double atlas::editor_flow::workspace::zoom() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L36)

Bounded scale from 0.25 to 4.

<a name="classatlas_1_1editor__flow_1_1workspace_1a55dd1d83116b88d4c8dcb98fd58e0bb9"></a>

### `allocate_id`

```cpp
std::string atlas::editor_flow::workspace::allocate_id(std::string_view prefix)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L37)

Never recycle tool IDs.

<a name="classatlas_1_1editor__flow_1_1workspace_1a76a1350961f6f4cb52fd5a2ded11624e"></a>

### `caption`

```cpp
std::string atlas::editor_flow::workspace::caption(const item_ref &item) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L38)

Effective display label.

<a name="classatlas_1_1editor__flow_1_1workspace_1a36ded455a657cf96342583b779522c6d"></a>

### `add_region`

```cpp
void atlas::editor_flow::workspace::add_region(ui_content::flow_region region)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L39)

Add an editable region declaration.

<a name="classatlas_1_1editor__flow_1_1workspace_1a4d21f244744ee8b9f20f30e74b1a9734"></a>

### `add_screen`

```cpp
void atlas::editor_flow::workspace::add_screen(ui_content::flow_screen screen, point at, std::string label={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L40)

Reject incompatible asset kinds.

<a name="classatlas_1_1editor__flow_1_1workspace_1acc32d790b94572d64113881a310a4d51"></a>

### `connect`

```cpp
void atlas::editor_flow::workspace::connect(ui_content::flow_transition route)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L42)

Stable ID, same-region permissions.

<a name="classatlas_1_1editor__flow_1_1workspace_1acfe9970419980134fb6005a780775d30"></a>

### `connect_screens`

```cpp
void atlas::editor_flow::workspace::connect_screens(std::string_view from, std::string_view to)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L43)

Default typed route.

<a name="classatlas_1_1editor__flow_1_1workspace_1ac4c372f4a4bd020980cfe9cdc58b303c"></a>

### `rekey_screen`

```cpp
void atlas::editor_flow::workspace::rekey_screen(std::string_view id, std::string key)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L44)

Unassociated draft screen only.

<a name="classatlas_1_1editor__flow_1_1workspace_1ae86ffacd479fad84bb57c592a9d4f608"></a>

### `update_region`

```cpp
void atlas::editor_flow::workspace::update_region(ui_content::flow_region region)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L45)

Preserve region identity.

<a name="classatlas_1_1editor__flow_1_1workspace_1a7ed7b70ea81c521192a04f4b15ec3839"></a>

### `update_screen`

```cpp
void atlas::editor_flow::workspace::update_screen(ui_content::flow_screen screen)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L46)

Preserve node identity.

<a name="classatlas_1_1editor__flow_1_1workspace_1a74552d83b38b116e3a39770fbc3002be"></a>

### `update_transition`

```cpp
void atlas::editor_flow::workspace::update_transition(ui_content::flow_transition route)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L47)

Preserve route identity.

<a name="classatlas_1_1editor__flow_1_1workspace_1a4fab39f0608923326be24f5b4cbc9677"></a>

### `rename`

```cpp
void atlas::editor_flow::workspace::rename(item_ref item, std::string label)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L48)

Captions never rename references.

<a name="classatlas_1_1editor__flow_1_1workspace_1a29df18a45809306880d66c0291ce223e"></a>

### `erase_selection`

```cpp
void atlas::editor_flow::workspace::erase_selection()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L49)

Remove selected declarations and dependent links atomically.

<a name="classatlas_1_1editor__flow_1_1workspace_1a88a35559e77869289bf0b2dc6453f5be"></a>

### `routes`

```cpp
std::vector< ui_content::flow_transition > atlas::editor_flow::workspace::routes(std::string_view source) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L51)

Only outgoing permissions, in authored order.

