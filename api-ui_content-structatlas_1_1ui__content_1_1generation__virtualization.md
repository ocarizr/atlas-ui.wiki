# atlas::ui_content::generation_virtualization

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L27)

Explicit outer cell extents; no uniform size is inferred from a shared template.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1generation__virtualization_1a76e7c8cc25a568c38c66caecddf796f8"></a>

### `height`

```cpp
float atlas::ui_content::generation_virtualization::height = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L29)

Positive fixed cell height, exclusive with height_field.

<a name="structatlas_1_1ui__content_1_1generation__virtualization_1a08eb54346215bc8bef13e6563c7e44fb"></a>

### `height_field`

```cpp
std::string atlas::ui_content::generation_virtualization::height_field {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L30)

Numeric collection field supplying exact outer cell heights.

<a name="structatlas_1_1ui__content_1_1generation__virtualization_1a19a81eaa4747f7905dc8ebf885e89cd4"></a>

### `empty_height`

```cpp
float atlas::ui_content::generation_virtualization::empty_height = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L31)

Absent-cell height; zero inherits a positive fixed height.

<a name="structatlas_1_1ui__content_1_1generation__virtualization_1a3d40a21f4914e9a9571a457a39d3eac7"></a>

### `overscan`

```cpp
std::size_t atlas::ui_content::generation_virtualization::overscan = 2
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L32)

Extra admitted cells on each edge of a nonempty viewport.

## Public Func

<a name="structatlas_1_1ui__content_1_1generation__virtualization_1a48e47cc0816a17df26fdd5e263747cf3"></a>

### `operator==`

```cpp
bool atlas::ui_content::generation_virtualization::operator==(const generation_virtualization &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L33)

Descriptor equality.

