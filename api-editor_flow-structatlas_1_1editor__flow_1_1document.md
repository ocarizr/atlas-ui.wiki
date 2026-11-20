# atlas::editor_flow::document

[Library index](library-editor_flow)

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/document.hpp#L37)

A structurally sound draft can contain disconnected nodes and unresolved references.

## Public Attrib

<a name="structatlas_1_1editor__flow_1_1document_1ad29202e598b65a844040873dbdb1da58"></a>

### `id`

```cpp
std::string atlas::editor_flow::document::id
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/document.hpp#L39)

Stable document identity supplied by project asset authoring.

<a name="structatlas_1_1editor__flow_1_1document_1acf51e75d4278b8734060b9a8a0934078"></a>

### `graph`

```cpp
ui_content::flow_document atlas::editor_flow::document::graph
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/document.hpp#L40)

Editable runtime declarations, possibly incomplete.

<a name="structatlas_1_1editor__flow_1_1document_1afc49c2739d1a5accb4399b67499e7ba8"></a>

### `layout`

```cpp
std::vector<item_layout> atlas::editor_flow::document::layout
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/document.hpp#L41)

Bounded editor-only positions/captions.

<a name="structatlas_1_1editor__flow_1_1document_1a6d3a9930a6ff73a98e633352b02ccd96"></a>

### `selection`

```cpp
item_ref atlas::editor_flow::document::selection {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/editor_flow/include/atlas/editor_flow/document.hpp#L42)

Existing graph item, or no selection.

