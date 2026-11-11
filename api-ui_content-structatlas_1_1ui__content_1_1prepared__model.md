# atlas::ui_content::prepared_model

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/ui_content/include/atlas/ui_content/instance.hpp#L17)

Prepared replacement for parsing a ViewModel asset at a specific revision.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1prepared__model_1ab74270bbf12a13fcff754a9d2d696c1a"></a>

### `source`

```cpp
assets::asset_ref atlas::ui_content::prepared_model::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/ui_content/include/atlas/ui_content/instance.hpp#L19)

Catalog ViewModel identity.

<a name="structatlas_1_1ui__content_1_1prepared__model_1a67d1891c9d656e8bd8015a855943359b"></a>

### `revision`

```cpp
std::uint64_t atlas::ui_content::prepared_model::revision
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/ui_content/include/atlas/ui_content/instance.hpp#L20)

Authored revision compiled into the factory.

<a name="structatlas_1_1ui__content_1_1prepared__model_1a9b1eea5ed65295110a5d8fdd03bcd9df"></a>

### `make`

```cpp
model_factory atlas::ui_content::prepared_model::make
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/ui_content/include/atlas/ui_content/instance.hpp#L21)

Construct a fresh instance per named context.

