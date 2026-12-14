# atlas::ui_content::prepared_widget

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/ui_content/include/atlas/ui_content/instance.hpp#L45)

Typed widget descriptor compiled at the exact mounted revision without runtime XML.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1prepared__widget_1a37f0eec93da33ff82deb8fcb23f2b8e8"></a>

### `source`

```cpp
assets::asset_ref atlas::ui_content::prepared_widget::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/ui_content/include/atlas/ui_content/instance.hpp#L47)

Widget catalog identity.

<a name="structatlas_1_1ui__content_1_1prepared__widget_1ae91af8c32ac23083c9ed179423494e81"></a>

### `revision`

```cpp
std::uint64_t atlas::ui_content::prepared_widget::revision = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/ui_content/include/atlas/ui_content/instance.hpp#L48)

Exact authored source revision.

<a name="structatlas_1_1ui__content_1_1prepared__widget_1a7b7e23ae75b61b25aea96167376d2c87"></a>

### `value`

```cpp
const document* atlas::ui_content::prepared_widget::value = nullptr
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/ui_content/include/atlas/ui_content/instance.hpp#L49)

Borrowed only while building the private composition.

