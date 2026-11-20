# atlas::editor_flow::session::revision_state

[Library index](library-editor_flow)

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/session.hpp#L55)

One immutable authored revision supports cheap history transfer.

## Public Attrib

<a name="structatlas_1_1editor__flow_1_1session_1_1revision__state_1a00dd62e751636941a1922d8cdce7ceb3"></a>

### `source`

```cpp
std::shared_ptr<const document> atlas::editor_flow::session::revision_state::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/session.hpp#L57)

Never shared mutably with a caller.

<a name="structatlas_1_1editor__flow_1_1session_1_1revision__state_1aa284c6dc4719125af8ed217becde533e"></a>

### `id`

```cpp
std::uint64_t atlas::editor_flow::session::revision_state::id
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/session.hpp#L58)

Monotonic allocation, never reused by divergent edits.

