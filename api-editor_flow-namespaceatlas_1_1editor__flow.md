# atlas::editor_flow

[Library index](library-editor_flow)

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/document.hpp#L8)



- [atlas::editor_flow::document](api-editor_flow-structatlas_1_1editor__flow_1_1document)

- [atlas::editor_flow::item_layout](api-editor_flow-structatlas_1_1editor__flow_1_1item__layout)

- [atlas::editor_flow::item_ref](api-editor_flow-structatlas_1_1editor__flow_1_1item__ref)

- [atlas::editor_flow::persistence](api-editor_flow-classatlas_1_1editor__flow_1_1persistence)

- [atlas::editor_flow::runtime_candidate](api-editor_flow-classatlas_1_1editor__flow_1_1runtime__candidate)

- [atlas::editor_flow::session](api-editor_flow-classatlas_1_1editor__flow_1_1session)

- [atlas::editor_flow::storage](api-editor_flow-structatlas_1_1editor__flow_1_1storage)

## Enum

<a name="document_8hpp_1aed5f8f39a0eb6981ae591de5415771d5"></a>

### `item_kind`

```cpp
item_kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/document.hpp#L11)

Identities belong to separate stable namespaces, independent of display labels.

<a name="document_8hpp_1aed5f8f39a0eb6981ae591de5415771d5a334c4a4c42fdb79d7ebc3e73b517e6f8"></a>

#### `none`

No selected item.

<a name="document_8hpp_1aed5f8f39a0eb6981ae591de5415771d5a960db2ed82202a9706b97775a4269378"></a>

#### `region`

Runtime region identity.

<a name="document_8hpp_1aed5f8f39a0eb6981ae591de5415771d5a599eba19aa93a929cb8589f148b8a6c4"></a>

#### `screen`

Runtime screen/node identity.

<a name="document_8hpp_1aed5f8f39a0eb6981ae591de5415771d5a1e3057527650f36abc8cfa0131920cda"></a>

#### `transition`

Runtime route/edge identity.

## Typedef

<a name="session_8hpp_1a5f8fb495a23e2183635730487791d531"></a>

### `asset_check`

```cpp
using atlas::editor_flow::asset_check = std::function<bool(assets::asset_ref)>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/session.hpp#L12)

Optional catalog-snapshot check; no storage is opened by the authoring library.

## Func

<a name="document_8hpp_1a99f0d44a45398210086c2b47803bee06"></a>

### `validate`

```cpp
void atlas::editor_flow::validate(const document &source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/document.hpp#L46)

Check draft shape, identities and budgets without requiring a runnable graph.

<a name="document_8hpp_1a7efc92a4e4b93d44a2f83c3e707b9494"></a>

### `read_xml`

```cpp
document atlas::editor_flow::read_xml(ui_content::xml_source source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/document.hpp#L48)

Read strict version 1 authoring XML; incomplete graph references remain authored.

<a name="document_8hpp_1a990eea60af39c134846fb82b476edba5"></a>

### `write_xml`

```cpp
std::string atlas::editor_flow::write_xml(const document &source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/document.hpp#L50)

Emit canonical version 1 authoring XML without filesystem access.

<a name="document_8hpp_1a0c5580324df3f81afea9ed17f0a6acab"></a>

### `import_runtime`

```cpp
document atlas::editor_flow::import_runtime(std::string id, ui_content::xml_source source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/document.hpp#L52)

Explicitly import strict runtime Flow XML while preserving every persistent identity.

<a name="persistence_8hpp_1a1a5d4276ea839184a0cd9e7dcac43a93"></a>

### `recovery_path`

```cpp
std::filesystem::path atlas::editor_flow::recovery_path(const std::filesystem::path &source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L24)

Keep recovery separate from source and from ordinary UI-document recovery files.

