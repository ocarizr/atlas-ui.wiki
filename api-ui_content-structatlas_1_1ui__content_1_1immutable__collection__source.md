# atlas::ui_content::immutable_collection_source

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/ui_content/include/atlas/ui_content/instance.hpp#L53)

Native read-only replacement for one named collection route; capture is copied at build.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1immutable__collection__source_1af121d7ef5d9a93e3809dd199a7aefd06"></a>

### `model`

```cpp
std::string_view atlas::ui_content::immutable_collection_source::model
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/ui_content/include/atlas/ui_content/instance.hpp#L55)

Document-local model namespace.

<a name="structatlas_1_1ui__content_1_1immutable__collection__source_1afda017e50d497374d058fad7e015c2bd"></a>

### `collection`

```cpp
std::string_view atlas::ui_content::immutable_collection_source::collection
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/ui_content/include/atlas/ui_content/instance.hpp#L56)

Resolved collection name.

<a name="structatlas_1_1ui__content_1_1immutable__collection__source_1a91aacf703f4bec2836318da858cb0c96"></a>

### `value`

```cpp
const mvvm::collection_view* atlas::ui_content::immutable_collection_source::value = nullptr
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/ui_content/include/atlas/ui_content/instance.hpp#L57)

Borrow only during construction.

