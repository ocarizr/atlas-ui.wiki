# atlas::editor_flow::item_ref

[Library index](library-editor_flow)

[Source](https://github.com/ocarizr/atlas-ui/blob/f39a702508a6bac18fd36c3edc89a5a91ff18337/libs/editor_flow/include/atlas/editor_flow/document.hpp#L20)

Stable graph item identity, never a vector offset or displayed name.

## Public Attrib

<a name="structatlas_1_1editor__flow_1_1item__ref_1a3f2cd8cc2a8d91ff1b8fd533b6fa20f8"></a>

### `kind`

```cpp
item_kind atlas::editor_flow::item_ref::kind = item_kind::none
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f39a702508a6bac18fd36c3edc89a5a91ff18337/libs/editor_flow/include/atlas/editor_flow/document.hpp#L22)

Explicit identity namespace.

<a name="structatlas_1_1editor__flow_1_1item__ref_1a108a5a590b6378222c247d3f5ab02bb3"></a>

### `id`

```cpp
std::string atlas::editor_flow::item_ref::id {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f39a702508a6bac18fd36c3edc89a5a91ff18337/libs/editor_flow/include/atlas/editor_flow/document.hpp#L23)

Empty only for no selection.

## Public Func

<a name="structatlas_1_1editor__flow_1_1item__ref_1af8813d42b67f0419c30fddd27ae6df08"></a>

### `operator==`

```cpp
bool atlas::editor_flow::item_ref::operator==(const item_ref &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f39a702508a6bac18fd36c3edc89a5a91ff18337/libs/editor_flow/include/atlas/editor_flow/document.hpp#L24)

Compare the complete identity.

