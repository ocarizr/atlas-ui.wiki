# atlas::ui_content::drag_source_definition

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui_content/include/atlas/ui_content/document.hpp#L115)

Serializable source policy; an empty type requests a dynamic Lua prepare offer.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1drag__source__definition_1a4c8a7fe6f565ac936bee45ccc64b6858"></a>

### `type`

```cpp
std::string atlas::ui_content::drag_source_definition::type
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui_content/include/atlas/ui_content/document.hpp#L117)

Stable payload type key.

<a name="structatlas_1_1ui__content_1_1drag__source__definition_1a437da23ff725d17743e1f17fd89279d5"></a>

### `text`

```cpp
std::string atlas::ui_content::drag_source_definition::text
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui_content/include/atlas/ui_content/document.hpp#L118)

Owned UTF-8 text, not a file path.

<a name="structatlas_1_1ui__content_1_1drag__source__definition_1a5522f006964431f4993427b24bbac059"></a>

### `operations`

```cpp
ui::drag_operations atlas::ui_content::drag_source_definition::operations = ui::drag_operations::copy
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui_content/include/atlas/ui_content/document.hpp#L119)

Copy/move capability.

<a name="structatlas_1_1ui__content_1_1drag__source__definition_1ae95ffe25886fd3db34b4f8e981d27bd0"></a>

### `threshold`

```cpp
float atlas::ui_content::drag_source_definition::threshold = 4
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui_content/include/atlas/ui_content/document.hpp#L120)

Logical pointer travel before lifting.

