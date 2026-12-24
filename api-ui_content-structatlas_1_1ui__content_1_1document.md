# atlas::ui_content::document

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/ui_content/include/atlas/ui_content/document.hpp#L184)

Ordered authoring data shared by parsed XML and prepared/native sources.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1document_1aaed65b1febd4dd4cb0c38fc58ef8fd15"></a>

### `models`

```cpp
std::vector<model_context> atlas::ui_content::document::models
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/ui_content/include/atlas/ui_content/document.hpp#L186)

Named ViewModel instances.

<a name="structatlas_1_1ui__content_1_1document_1ab49da362607e4c43ff943aee9069fa78"></a>

### `elements`

```cpp
std::vector<element> atlas::ui_content::document::elements
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/ui_content/include/atlas/ui_content/document.hpp#L187)

Parent-before-child order preserves sibling order.

<a name="structatlas_1_1ui__content_1_1document_1a412f715c676619a8ab5004d25e5e3371"></a>

### `presentation`

```cpp
presentation_options atlas::ui_content::document::presentation {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/ui_content/include/atlas/ui_content/document.hpp#L188)

Stable authored kind and popup defaults.

<a name="structatlas_1_1ui__content_1_1document_1a709e23754d1e385c3e0ec5c46d6c819d"></a>

### `focus_input`

```cpp
std::optional<navigation_input> atlas::ui_content::document::focus_input {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/ui_content/include/atlas/ui_content/document.hpp#L189)

Device-independent navigation opt-in.

<a name="structatlas_1_1ui__content_1_1document_1a1d1380d21a0f4196121d1ccdfe649da6"></a>

### `entry_templates`

```cpp
std::vector<entry_template_reference> atlas::ui_content::document::entry_templates {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/ui_content/include/atlas/ui_content/document.hpp#L190)

Reusable widget aliases.

<a name="structatlas_1_1ui__content_1_1document_1af5fda7477e882d0c0d5e397a84d512a6"></a>

### `item_context`

```cpp
std::optional<item_context_definition> atlas::ui_content::document::item_context {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/ui_content/include/atlas/ui_content/document.hpp#L191)

Widget item schema, if required.

<a name="structatlas_1_1ui__content_1_1document_1ad856b675eeadfcfede0bfb73b21f2120"></a>

### `script`

```cpp
std::optional<widget_behavior> atlas::ui_content::document::script {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/ui_content/include/atlas/ui_content/document.hpp#L192)

Behavior of the complete current widget instance.

<a name="structatlas_1_1ui__content_1_1document_1a398d4cd2b427020de73a98716a5ee6d7"></a>

### `animations`

```cpp
std::vector<authored_animation> atlas::ui_content::document::animations {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/ui_content/include/atlas/ui_content/document.hpp#L193)

Clips owned by this document.

