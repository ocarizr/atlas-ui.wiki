# atlas::ui::logical_item

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/35c22af791deeecabbae8235bf41ecdaac97e0fe/libs/ui/include/atlas/ui/virtual_source.hpp#L15)

Source-owned exact row geometry and binding revision.

## Public Attrib

<a name="structatlas_1_1ui_1_1logical__item_1aff097913b75847dfe9fe14f213d1082e"></a>

### `key`

```cpp
item_key atlas::ui::logical_item::key = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/35c22af791deeecabbae8235bf41ecdaac97e0fe/libs/ui/include/atlas/ui/virtual_source.hpp#L17)

Unique within one immutable source.

<a name="structatlas_1_1ui_1_1logical__item_1a301af153da6fb7b32a93f1f0aaf47287"></a>

### `offset`

```cpp
float atlas::ui::logical_item::offset = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/35c22af791deeecabbae8235bf41ecdaac97e0fe/libs/ui/include/atlas/ui/virtual_source.hpp#L18)

Leading position in the complete logical content.

<a name="structatlas_1_1ui_1_1logical__item_1ae6478871b59af363ca3b6818b5c38333"></a>

### `height`

```cpp
float atlas::ui::logical_item::height = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/35c22af791deeecabbae8235bf41ecdaac97e0fe/libs/ui/include/atlas/ui/virtual_source.hpp#L19)

Strictly positive exact outer row height.

<a name="structatlas_1_1ui_1_1logical__item_1aef8069275cf72169feb7c536b653ad7f"></a>

### `revision`

```cpp
std::uint64_t atlas::ui::logical_item::revision = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/35c22af791deeecabbae8235bf41ecdaac97e0fe/libs/ui/include/atlas/ui/virtual_source.hpp#L20)

Change when bindings/resources must be recreated.

