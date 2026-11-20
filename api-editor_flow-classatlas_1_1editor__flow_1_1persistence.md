# atlas::editor_flow::persistence

[Library index](library-editor_flow)

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L27)

Own one persistent graph; the editor workspace can retain multiple independent owners.

## Public Func

<a name="classatlas_1_1editor__flow_1_1persistence_1aa6ebb487583095f82ecd9b8ac20e7c92"></a>

### `persistence`

```cpp
atlas::editor_flow::persistence::persistence(std::filesystem::path path, storage files, bool restore=false, diagnostics::services sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L32)

Open source without consuming a preexisting checkpoint; restore bypasses malformed source.

<a name="classatlas_1_1editor__flow_1_1persistence_1a7e2c7f3a14a3f4481b8386525f3a21ae"></a>

### `persistence`

```cpp
atlas::editor_flow::persistence::persistence(std::filesystem::path path, document initial, storage files, diagnostics::services sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L35)

Create a new unsaved owner only when neither source nor recovery already exists.

<a name="classatlas_1_1editor__flow_1_1persistence_1a5a9ac060e97f26295527b33d6162984f"></a>

### `edit`

```cpp
session & atlas::editor_flow::persistence::edit()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L37)

Mutable authoring remains on the opening thread.

<a name="classatlas_1_1editor__flow_1_1persistence_1a5da185afacf6b25cc064f5ba20e1fa68"></a>

### `recovery_pending`

```cpp
bool atlas::editor_flow::persistence::recovery_pending() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L39)

Existing checkpoint awaits an explicit decision.

<a name="classatlas_1_1editor__flow_1_1persistence_1affdb71802ff3bc8954c88dfd886b9cba"></a>

### `save`

```cpp
void atlas::editor_flow::persistence::save()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L40)

Save even incomplete drafts; mark clean only after complete cleanup.

<a name="classatlas_1_1editor__flow_1_1persistence_1a5a807b19bb2544261fa53f0db1101609"></a>

### `checkpoint`

```cpp
void atlas::editor_flow::persistence::checkpoint()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L41)

Preserve pending old recovery and skip an unchanged authored revision.

<a name="classatlas_1_1editor__flow_1_1persistence_1a1a03bc2058f9f680bbc6206050d248d6"></a>

### `recover`

```cpp
bool atlas::editor_flow::persistence::recover()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L42)

Restore as an undoable dirty edit; source remains untouched.

<a name="classatlas_1_1editor__flow_1_1persistence_1a27abe0f45f405ba35c8cdbf99c84b84f"></a>

### `discard_recovery`

```cpp
void atlas::editor_flow::persistence::discard_recovery()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L43)

Explicitly remove old recovery before starting fresh checkpoints.

<a name="classatlas_1_1editor__flow_1_1persistence_1a030c314029c8a5d3da2d9c77ade2ba71"></a>

### `close`

```cpp
void atlas::editor_flow::persistence::close(bool discard)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L44)

Preserve unsaved edits, or explicitly retire their checkpoint.

