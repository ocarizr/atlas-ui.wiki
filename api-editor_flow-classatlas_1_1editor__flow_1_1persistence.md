# atlas::editor_flow::persistence

[Library index](library-editor_flow)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L27)

Own one persistent graph; the editor workspace can retain multiple independent owners.

## Public Func

<a name="classatlas_1_1editor__flow_1_1persistence_1aa6ebb487583095f82ecd9b8ac20e7c92"></a>

### `persistence`

```cpp
atlas::editor_flow::persistence::persistence(std::filesystem::path path, storage files, bool restore=false, diagnostics::services sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L32)

Open source without consuming a preexisting checkpoint; restore bypasses malformed source.

<a name="classatlas_1_1editor__flow_1_1persistence_1a7f0e80c889d1179a53a192d763e26b76"></a>

### `persistence`

```cpp
atlas::editor_flow::persistence::persistence(std::filesystem::path path, document initial, storage files, diagnostics::services sinks={}, bool preserve_recovery=false)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L36)

Create an unsaved owner. Explicit protected-open mode retains an orphan checkpoint for a restore/discard decision, without restoring its graph implicitly.

<a name="classatlas_1_1editor__flow_1_1persistence_1a5a9ac060e97f26295527b33d6162984f"></a>

### `edit`

```cpp
session & atlas::editor_flow::persistence::edit()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L38)

Mutable authoring remains on the opening thread.

<a name="classatlas_1_1editor__flow_1_1persistence_1a158f4cb3965e540143317a2a97c17131"></a>

### `pristine_creation`

```cpp
bool atlas::editor_flow::persistence::pristine_creation() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L40)

An unchanged newly created revision with no unresolved recovery decision.

<a name="classatlas_1_1editor__flow_1_1persistence_1a5da185afacf6b25cc064f5ba20e1fa68"></a>

### `recovery_pending`

```cpp
bool atlas::editor_flow::persistence::recovery_pending() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L42)

Existing checkpoint awaits an explicit decision.

<a name="classatlas_1_1editor__flow_1_1persistence_1acfc230eee17434af8f24d28c9470f71a"></a>

### `save_if_resolved`

```cpp
bool atlas::editor_flow::persistence::save_if_resolved()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L44)

Return false before any I/O for pending recovery. Storage errors still propagate.

<a name="classatlas_1_1editor__flow_1_1persistence_1affdb71802ff3bc8954c88dfd886b9cba"></a>

### `save`

```cpp
void atlas::editor_flow::persistence::save()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L45)

Save an incomplete or complete draft, rejecting unresolved recovery.

<a name="classatlas_1_1editor__flow_1_1persistence_1a5a807b19bb2544261fa53f0db1101609"></a>

### `checkpoint`

```cpp
void atlas::editor_flow::persistence::checkpoint()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L46)

Preserve pending old recovery and skip an unchanged authored revision.

<a name="classatlas_1_1editor__flow_1_1persistence_1a1a03bc2058f9f680bbc6206050d248d6"></a>

### `recover`

```cpp
bool atlas::editor_flow::persistence::recover()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L47)

Restore as an undoable dirty edit; source remains untouched.

<a name="classatlas_1_1editor__flow_1_1persistence_1a27abe0f45f405ba35c8cdbf99c84b84f"></a>

### `discard_recovery`

```cpp
void atlas::editor_flow::persistence::discard_recovery()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L48)

Explicitly remove old recovery before starting fresh checkpoints.

<a name="classatlas_1_1editor__flow_1_1persistence_1a030c314029c8a5d3da2d9c77ade2ba71"></a>

### `close`

```cpp
void atlas::editor_flow::persistence::close(bool discard)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L49)

Preserve unsaved edits, or explicitly retire their checkpoint.

