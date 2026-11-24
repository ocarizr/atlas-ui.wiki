# atlas::ui_content::document

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/ui_content/include/atlas/ui_content/document.hpp#L129)

Ordered authoring data shared by parsed XML and prepared/native sources.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1document_1aaed65b1febd4dd4cb0c38fc58ef8fd15"></a>

### `models`

```cpp
std::vector<model_context> atlas::ui_content::document::models
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/ui_content/include/atlas/ui_content/document.hpp#L131)

Named ViewModel instances.

<a name="structatlas_1_1ui__content_1_1document_1ab49da362607e4c43ff943aee9069fa78"></a>

### `elements`

```cpp
std::vector<element> atlas::ui_content::document::elements
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/ui_content/include/atlas/ui_content/document.hpp#L132)

Parent-before-child order preserves sibling order.

<a name="structatlas_1_1ui__content_1_1document_1a412f715c676619a8ab5004d25e5e3371"></a>

### `presentation`

```cpp
presentation_options atlas::ui_content::document::presentation {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/ui_content/include/atlas/ui_content/document.hpp#L133)

Stable authored kind and popup defaults.

