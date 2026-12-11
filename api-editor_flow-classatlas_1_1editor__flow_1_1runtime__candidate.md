# atlas::editor_flow::runtime_candidate

[Library index](library-editor_flow)

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/editor_flow/include/atlas/editor_flow/session.hpp#L15)

Only the session can construct a compiled, generation-bound candidate.

## Public Func

<a name="classatlas_1_1editor__flow_1_1runtime__candidate_1a2b1396604955a41a2882a97216020fbc"></a>

### `graph`

```cpp
const ui_content::flow_document & atlas::editor_flow::runtime_candidate::graph() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/editor_flow/include/atlas/editor_flow/session.hpp#L18)

Immutable runtime values.

<a name="classatlas_1_1editor__flow_1_1runtime__candidate_1afc907561081ddd78f4f7a267111df62e"></a>

### `xml`

```cpp
std::string atlas::editor_flow::runtime_candidate::xml() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/editor_flow/include/atlas/editor_flow/session.hpp#L19)

Canonical runtime XML, with no editor metadata.

<a name="classatlas_1_1editor__flow_1_1runtime__candidate_1a981e880680b9654e0f5ca7a7b0bba845"></a>

### `conditions`

```cpp
const std::vector< transition_conditions > & atlas::editor_flow::runtime_candidate::conditions() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/editor_flow/include/atlas/editor_flow/session.hpp#L22)

Persistent predicates retained for explicit owner-domain resolution by the preview host.

