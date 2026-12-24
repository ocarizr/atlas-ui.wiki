# atlas::editor_flow::session::revision_state

[Library index](library-editor_flow)

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/editor_flow/include/atlas/editor_flow/session.hpp#L66)

One immutable authored revision supports cheap history transfer.

## Public Attrib

<a name="structatlas_1_1editor__flow_1_1session_1_1revision__state_1a00dd62e751636941a1922d8cdce7ceb3"></a>

### `source`

```cpp
std::shared_ptr<const document> atlas::editor_flow::session::revision_state::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/editor_flow/include/atlas/editor_flow/session.hpp#L68)

Never shared mutably with a caller.

<a name="structatlas_1_1editor__flow_1_1session_1_1revision__state_1aa284c6dc4719125af8ed217becde533e"></a>

### `id`

```cpp
std::uint64_t atlas::editor_flow::session::revision_state::id
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/editor_flow/include/atlas/editor_flow/session.hpp#L69)

Monotonic allocation, never reused by divergent edits.

