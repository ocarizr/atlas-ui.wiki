# atlas::editor_flow::storage

[Library index](library-editor_flow)

[Source](https://github.com/ocarizr/atlas-ui/blob/99b2ae7cddfd7bfa4d1df97eda7ec60196e2deff/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L13)

Host-authorized paths; reads use the streamer and writes replace complete files atomically.

## Public Attrib

<a name="structatlas_1_1editor__flow_1_1storage_1a0ac85e10b5137104919486d94ca6259a"></a>

### `read`

```cpp
std::function<std::optional<std::string>(const std::filesystem::path&)> atlas::editor_flow::storage::read
```

[Source](https://github.com/ocarizr/atlas-ui/blob/99b2ae7cddfd7bfa4d1df97eda7ec60196e2deff/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L16)

Missing returns empty.

<a name="structatlas_1_1editor__flow_1_1storage_1a7b1307b2697c05f27991777f3a066d3e"></a>

### `write`

```cpp
std::function<void(const std::filesystem::path&, std::string_view)> atlas::editor_flow::storage::write
```

[Source](https://github.com/ocarizr/atlas-ui/blob/99b2ae7cddfd7bfa4d1df97eda7ec60196e2deff/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L18)

All-or-old replacement.

<a name="structatlas_1_1editor__flow_1_1storage_1ac5329d1eb2099e43412f5abd1a80eab8"></a>

### `remove`

```cpp
std::function<void(const std::filesystem::path&)> atlas::editor_flow::storage::remove
```

[Source](https://github.com/ocarizr/atlas-ui/blob/99b2ae7cddfd7bfa4d1df97eda7ec60196e2deff/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L20)

Absence succeeds; other failures throw.

