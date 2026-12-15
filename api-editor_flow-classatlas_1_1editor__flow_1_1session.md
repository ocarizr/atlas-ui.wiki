# atlas::editor_flow::session

[Library index](library-editor_flow)

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/editor_flow/include/atlas/editor_flow/session.hpp#L35)

Draft editing never mutates the last published runtime snapshot.

- [atlas::editor_flow::session::revision_state](api-editor_flow-structatlas_1_1editor__flow_1_1session_1_1revision__state)

## Public Func

<a name="classatlas_1_1editor__flow_1_1session_1aa46348d29db8ffb2a04bb31852f914fd"></a>

### `session`

```cpp
atlas::editor_flow::session::session(document source, bool saved=true, std::size_t history=64, diagnostics::services sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/editor_flow/include/atlas/editor_flow/session.hpp#L39)

Retain an independent document; bounded history counts retained revisions.

<a name="classatlas_1_1editor__flow_1_1session_1adfaeb15a9bc58d3f1db1b0fbf11d6d93"></a>

### `session`

```cpp
atlas::editor_flow::session::session(const session &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/editor_flow/include/atlas/editor_flow/session.hpp#L41)

One mutable coordinator owner.

<a name="classatlas_1_1editor__flow_1_1session_1a9406208541d89d40f35d7a42c819b238"></a>

### `operator=`

```cpp
session & atlas::editor_flow::session::operator=(const session &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/editor_flow/include/atlas/editor_flow/session.hpp#L42)

Never copy history ownership.

<a name="classatlas_1_1editor__flow_1_1session_1aa89cc6cdc0cb291dbda3bfec59af2f91"></a>

### `current`

```cpp
const document & atlas::editor_flow::session::current() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/editor_flow/include/atlas/editor_flow/session.hpp#L43)

Borrow until the next accepted edit.

<a name="classatlas_1_1editor__flow_1_1session_1a2cb8738fb2095349dc9cc36ff339510e"></a>

### `revision`

```cpp
std::uint64_t atlas::editor_flow::session::revision() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/editor_flow/include/atlas/editor_flow/session.hpp#L44)

Stable revision, restored by undo/redo.

<a name="classatlas_1_1editor__flow_1_1session_1ad9db50e990a7a50b49b5bcdbc8ed74ca"></a>

### `dirty`

```cpp
bool atlas::editor_flow::session::dirty() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/editor_flow/include/atlas/editor_flow/session.hpp#L45)

True until this exact revision is saved.

<a name="classatlas_1_1editor__flow_1_1session_1a5e7df2e395a8e2feb9de6c434620d0da"></a>

### `can_undo`

```cpp
bool atlas::editor_flow::session::can_undo() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/editor_flow/include/atlas/editor_flow/session.hpp#L46)

Retained earlier revision exists.

<a name="classatlas_1_1editor__flow_1_1session_1a42025b356641953181b9ebcaa136eaac"></a>

### `can_redo`

```cpp
bool atlas::editor_flow::session::can_redo() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/editor_flow/include/atlas/editor_flow/session.hpp#L47)

Retained later revision exists.

<a name="classatlas_1_1editor__flow_1_1session_1a5014720465503615b2ab2eedcf7faf4f"></a>

### `apply`

```cpp
void atlas::editor_flow::session::apply(document source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/editor_flow/include/atlas/editor_flow/session.hpp#L48)

Publish a structurally valid draft as one undoable edit.

<a name="classatlas_1_1editor__flow_1_1session_1ad2bdd646974d2e037aa7e4d8959cb76a"></a>

### `undo`

```cpp
bool atlas::editor_flow::session::undo()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/editor_flow/include/atlas/editor_flow/session.hpp#L49)

Restore source, graph metadata and selection together.

<a name="classatlas_1_1editor__flow_1_1session_1a0156561b00351e0529f5cac880a61ed7"></a>

### `redo`

```cpp
bool atlas::editor_flow::session::redo()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/editor_flow/include/atlas/editor_flow/session.hpp#L50)

Restore an exact previously accepted revision.

<a name="classatlas_1_1editor__flow_1_1session_1aea0040c5eeb47dc279426cff64559ccb"></a>

### `mark_saved`

```cpp
void atlas::editor_flow::session::mark_saved()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/editor_flow/include/atlas/editor_flow/session.hpp#L51)

Call only after durable source write and recovery cleanup.

<a name="classatlas_1_1editor__flow_1_1session_1a2c06f7154f1268dd5ca1fb11cc5f5e73"></a>

### `compile`

```cpp
runtime_candidate atlas::editor_flow::session::compile(const asset_check &assets={}) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/editor_flow/include/atlas/editor_flow/session.hpp#L53)

Validate a private candidate against topology and optional immutable asset catalog.

<a name="classatlas_1_1editor__flow_1_1session_1ae0242f30e27094dcafb33b1dcea593fd"></a>

### `publish`

```cpp
bool atlas::editor_flow::session::publish(const runtime_candidate &candidate)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/editor_flow/include/atlas/editor_flow/session.hpp#L55)

Reject foreign/stale candidates without changing the last valid runtime snapshot.

<a name="classatlas_1_1editor__flow_1_1session_1a531af4a3ffa81be95387bcaecddc63ad"></a>

### `published`

```cpp
std::shared_ptr< const runtime_candidate > atlas::editor_flow::session::published() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/editor_flow/include/atlas/editor_flow/session.hpp#L57)

Retain the last valid runtime independently from dirty drafts and their history.

