# atlas::ui::image_sampling

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/2f82e8c27cfb02e58275ac6eb75dd462436e682e/libs/ui/include/atlas/ui/image_fit.hpp#L18)

Optional paint metadata, separate from common layout requests.

## Public Attrib

<a name="structatlas_1_1ui_1_1image__sampling_1ace257de124ae84af003e31295676e29e"></a>

### `source`

```cpp
layout_extent atlas::ui::image_sampling::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2f82e8c27cfb02e58275ac6eb75dd462436e682e/libs/ui/include/atlas/ui/image_fit.hpp#L20)

Positive finite source dimensions, independent of decoded storage.

<a name="structatlas_1_1ui_1_1image__sampling_1a84cff49ce01c07e85ccb6c3cff74af88"></a>

### `fit`

```cpp
image_fit atlas::ui::image_sampling::fit = image_fit::stretch
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2f82e8c27cfb02e58275ac6eb75dd462436e682e/libs/ui/include/atlas/ui/image_fit.hpp#L21)

Explicit aspect policy.

## Public Func

<a name="structatlas_1_1ui_1_1image__sampling_1a1d0663b7701f483f6c99a6aace722e12"></a>

### `operator==`

```cpp
bool atlas::ui::image_sampling::operator==(const image_sampling &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2f82e8c27cfb02e58275ac6eb75dd462436e682e/libs/ui/include/atlas/ui/image_fit.hpp#L22)

Compare typed image parameters.

