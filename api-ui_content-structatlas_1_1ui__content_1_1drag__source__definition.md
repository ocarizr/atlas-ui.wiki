# atlas::ui_content::drag_source_definition

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/f39a702508a6bac18fd36c3edc89a5a91ff18337/libs/ui_content/include/atlas/ui_content/document.hpp#L99)

Serializable source policy; an empty type requests a dynamic Lua prepare offer.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1drag__source__definition_1a4c8a7fe6f565ac936bee45ccc64b6858"></a>

### `type`

```cpp
std::string atlas::ui_content::drag_source_definition::type
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f39a702508a6bac18fd36c3edc89a5a91ff18337/libs/ui_content/include/atlas/ui_content/document.hpp#L101)

Stable payload type key.

<a name="structatlas_1_1ui__content_1_1drag__source__definition_1a437da23ff725d17743e1f17fd89279d5"></a>

### `text`

```cpp
std::string atlas::ui_content::drag_source_definition::text
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f39a702508a6bac18fd36c3edc89a5a91ff18337/libs/ui_content/include/atlas/ui_content/document.hpp#L102)

Owned UTF-8 text, not a file path.

<a name="structatlas_1_1ui__content_1_1drag__source__definition_1a5522f006964431f4993427b24bbac059"></a>

### `operations`

```cpp
ui::drag_operations atlas::ui_content::drag_source_definition::operations = ui::drag_operations::copy
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f39a702508a6bac18fd36c3edc89a5a91ff18337/libs/ui_content/include/atlas/ui_content/document.hpp#L103)

Copy/move capability.

<a name="structatlas_1_1ui__content_1_1drag__source__definition_1ae95ffe25886fd3db34b4f8e981d27bd0"></a>

### `threshold`

```cpp
float atlas::ui_content::drag_source_definition::threshold = 4
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f39a702508a6bac18fd36c3edc89a5a91ff18337/libs/ui_content/include/atlas/ui_content/document.hpp#L104)

Logical pointer travel before lifting.

