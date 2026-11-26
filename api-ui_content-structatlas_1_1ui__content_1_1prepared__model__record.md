# atlas::ui_content::prepared_model_record

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/0d725ebdbd9158ac5a16b3b0fac4ac72e5649329/libs/ui_content/include/atlas/ui_content/prepared.hpp#L26)

Immutable ViewModel schema whose identity and revision remain catalog-backed.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1prepared__model__record_1a36ea19702ebf1e7040d670a473e4e95c"></a>

### `source`

```cpp
assets::asset_ref atlas::ui_content::prepared_model_record::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0d725ebdbd9158ac5a16b3b0fac4ac72e5649329/libs/ui_content/include/atlas/ui_content/prepared.hpp#L28)

Shared source for any number of named model contexts.

<a name="structatlas_1_1ui__content_1_1prepared__model__record_1ac005183de65e4eaa5e0a3a154d0ac46a"></a>

### `value`

```cpp
std::optional<mvvm::schema> atlas::ui_content::prepared_model_record::value
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0d725ebdbd9158ac5a16b3b0fac4ac72e5649329/libs/ui_content/include/atlas/ui_content/prepared.hpp#L29)

Validated schema owning fields and signal protocols.

