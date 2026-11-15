# atlas::ui_content::prepared_model

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/instance.hpp#L19)

Prepared replacement for parsing a ViewModel asset at a specific revision.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1prepared__model_1ab74270bbf12a13fcff754a9d2d696c1a"></a>

### `source`

```cpp
assets::asset_ref atlas::ui_content::prepared_model::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/instance.hpp#L21)

Catalog ViewModel identity.

<a name="structatlas_1_1ui__content_1_1prepared__model_1a67d1891c9d656e8bd8015a855943359b"></a>

### `revision`

```cpp
std::uint64_t atlas::ui_content::prepared_model::revision
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/instance.hpp#L22)

Authored revision compiled into the factory.

<a name="structatlas_1_1ui__content_1_1prepared__model_1a9b1eea5ed65295110a5d8fdd03bcd9df"></a>

### `make`

```cpp
model_factory atlas::ui_content::prepared_model::make
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/instance.hpp#L23)

Construct a fresh instance per named context.

