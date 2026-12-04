# atlas::editor_flow::authored_condition

[Library index](library-editor_flow)

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/editor_flow/include/atlas/editor_flow/document.hpp#L37)

Persistent predicate IDs and scalar arguments, never Lua/domain lifetime tokens.

## Public Attrib

<a name="structatlas_1_1editor__flow_1_1authored__condition_1a1905e5ec6e6afe49f8d035ae0d732b14"></a>

### `callable`

```cpp
std::string atlas::editor_flow::authored_condition::callable {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/editor_flow/include/atlas/editor_flow/document.hpp#L39)

Empty for an AND group; namespaced predicate ID for a leaf.

<a name="structatlas_1_1editor__flow_1_1authored__condition_1a916cfe2f17ab35b4d633265b6e413f18"></a>

### `context`

```cpp
std::string atlas::editor_flow::authored_condition::context {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/editor_flow/include/atlas/editor_flow/document.hpp#L40)

Named model context for a predicate leaf.

<a name="structatlas_1_1editor__flow_1_1authored__condition_1a696bed40ba09eec1d75e6ec56d31a2a3"></a>

### `arguments`

```cpp
std::vector<mvvm::value> atlas::editor_flow::authored_condition::arguments {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/editor_flow/include/atlas/editor_flow/document.hpp#L41)

Exact scalar inputs.

<a name="structatlas_1_1editor__flow_1_1authored__condition_1af64907967b2cb3d83af1e83d269addb7"></a>

### `children`

```cpp
std::vector<authored_condition> atlas::editor_flow::authored_condition::children {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/editor_flow/include/atlas/editor_flow/document.hpp#L42)

Ordered short-circuit AND members.

<a name="structatlas_1_1editor__flow_1_1authored__condition_1a55c65c8a28c849c56da4a10bd16cc25e"></a>

### `negate`

```cpp
bool atlas::editor_flow::authored_condition::negate = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/editor_flow/include/atlas/editor_flow/document.hpp#L43)

Invert only a successfully evaluated value, never an error.

