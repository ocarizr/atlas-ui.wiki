# atlas::ui_content::document

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/097bdf08a9d9c14dd654699d4a710763f276b5e6/libs/ui_content/include/atlas/ui_content/document.hpp#L162)

Ordered authoring data shared by parsed XML and prepared/native sources.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1document_1aaed65b1febd4dd4cb0c38fc58ef8fd15"></a>

### `models`

```cpp
std::vector<model_context> atlas::ui_content::document::models
```

[Source](https://github.com/ocarizr/atlas-ui/blob/097bdf08a9d9c14dd654699d4a710763f276b5e6/libs/ui_content/include/atlas/ui_content/document.hpp#L164)

Named ViewModel instances.

<a name="structatlas_1_1ui__content_1_1document_1ab49da362607e4c43ff943aee9069fa78"></a>

### `elements`

```cpp
std::vector<element> atlas::ui_content::document::elements
```

[Source](https://github.com/ocarizr/atlas-ui/blob/097bdf08a9d9c14dd654699d4a710763f276b5e6/libs/ui_content/include/atlas/ui_content/document.hpp#L165)

Parent-before-child order preserves sibling order.

<a name="structatlas_1_1ui__content_1_1document_1a412f715c676619a8ab5004d25e5e3371"></a>

### `presentation`

```cpp
presentation_options atlas::ui_content::document::presentation {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/097bdf08a9d9c14dd654699d4a710763f276b5e6/libs/ui_content/include/atlas/ui_content/document.hpp#L166)

Stable authored kind and popup defaults.

<a name="structatlas_1_1ui__content_1_1document_1a709e23754d1e385c3e0ec5c46d6c819d"></a>

### `focus_input`

```cpp
std::optional<navigation_input> atlas::ui_content::document::focus_input {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/097bdf08a9d9c14dd654699d4a710763f276b5e6/libs/ui_content/include/atlas/ui_content/document.hpp#L167)

Device-independent navigation opt-in.

