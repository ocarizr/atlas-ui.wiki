# atlas::ui_content::palette_asset

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/ui_content/include/atlas/ui_content/palette.hpp#L24)

Retain the exact catalog generation until the owner commits the loaded palette.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1palette__asset_1a05345e0bdc2b09a6b6b7823cf8033c72"></a>

### `stamp`

```cpp
streaming::read_stamp atlas::ui_content::palette_asset::stamp
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/ui_content/include/atlas/ui_content/palette.hpp#L26)

Source identity, revision and mount generation.

<a name="structatlas_1_1ui__content_1_1palette__asset_1a93535bd89064f14de030802898beeaf8"></a>

### `value`

```cpp
std::shared_ptr<const ui::palette> atlas::ui_content::palette_asset::value
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/ui_content/include/atlas/ui_content/palette.hpp#L27)

Fully validated, independent immutable candidate.

