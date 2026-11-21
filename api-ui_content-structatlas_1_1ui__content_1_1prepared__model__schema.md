# atlas::ui_content::prepared_model_schema

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/ui_content/include/atlas/ui_content/instance.hpp#L36)

Revision-checked schema borrowed only during construction.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1prepared__model__schema_1ad44997255e2cfc667548c17a6c8152f7"></a>

### `source`

```cpp
assets::asset_ref atlas::ui_content::prepared_model_schema::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/ui_content/include/atlas/ui_content/instance.hpp#L38)

Catalog ViewModel identity.

<a name="structatlas_1_1ui__content_1_1prepared__model__schema_1accdf14dd9632b790aa4c5592873742d9"></a>

### `revision`

```cpp
std::uint64_t atlas::ui_content::prepared_model_schema::revision = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/ui_content/include/atlas/ui_content/instance.hpp#L39)

Authored revision represented by the schema.

<a name="structatlas_1_1ui__content_1_1prepared__model__schema_1aa1847c41d2cd64a7c6a9201655301ebc"></a>

### `value`

```cpp
const mvvm::schema* atlas::ui_content::prepared_model_schema::value = nullptr
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/ui_content/include/atlas/ui_content/instance.hpp#L40)

Immutable schema used for independent instances.

