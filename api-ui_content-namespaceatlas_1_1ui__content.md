# atlas::ui_content

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/ui_content/include/atlas/ui_content/animation.hpp#L11)



- [atlas::ui_content::action_binding](api-ui_content-structatlas_1_1ui__content_1_1action__binding)

- [atlas::ui_content::animation_clip](api-ui_content-structatlas_1_1ui__content_1_1animation__clip)

- [atlas::ui_content::animation_key](api-ui_content-structatlas_1_1ui__content_1_1animation__key)

- [atlas::ui_content::animation_track](api-ui_content-structatlas_1_1ui__content_1_1animation__track)

- [atlas::ui_content::behavior](api-ui_content-structatlas_1_1ui__content_1_1behavior)

- [atlas::ui_content::construction](api-ui_content-structatlas_1_1ui__content_1_1construction)

- [atlas::ui_content::document](api-ui_content-structatlas_1_1ui__content_1_1document)

- [atlas::ui_content::element](api-ui_content-structatlas_1_1ui__content_1_1element)

- [atlas::ui_content::instance](api-ui_content-classatlas_1_1ui__content_1_1instance)

- [atlas::ui_content::model_context](api-ui_content-structatlas_1_1ui__content_1_1model__context)

- [atlas::ui_content::prepared_model](api-ui_content-structatlas_1_1ui__content_1_1prepared__model)

- [atlas::ui_content::property_binding](api-ui_content-structatlas_1_1ui__content_1_1property__binding)

- [atlas::ui_content::sibling_boundary](api-ui_content-structatlas_1_1ui__content_1_1sibling__boundary)

- [atlas::ui_content::xml_source](api-ui_content-structatlas_1_1ui__content_1_1xml__source)

## Enum

<a name="animation_8hpp_1a48ba78766f9a4f86d524adf2ab18ed39"></a>

### `animation_curve`

```cpp
animation_curve
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/ui_content/include/atlas/ui_content/animation.hpp#L16)

Interpolation from a key to the following key in the same track.

<a name="animation_8hpp_1a48ba78766f9a4f86d524adf2ab18ed39a2764ca9d34e90313978d044f27ae433b"></a>

#### `step`

Hold until the following key.

<a name="animation_8hpp_1a48ba78766f9a4f86d524adf2ab18ed39a9a932b3cb396238423eb2f33ec17d6aa"></a>

#### `linear`

Interpolate by normalized time.

<a name="animation_8hpp_1a48ba78766f9a4f86d524adf2ab18ed39a5d7a57b59b29ec2589d94b4e92d0071e"></a>

#### `smoothstep`

Apply cubic easing with zero slope at each endpoint.

<a name="animation_8hpp_1ada164f19770c2cd8113371dcbec9183b"></a>

### `animation_repeat`

```cpp
animation_repeat
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/ui_content/include/atlas/ui_content/animation.hpp#L47)

Treatment of the terminal clip time.

<a name="animation_8hpp_1ada164f19770c2cd8113371dcbec9183bae2eff6c2dafd909df8508f891b385d88"></a>

#### `once`

Clamp to the terminal sample and signal completion.

<a name="animation_8hpp_1ada164f19770c2cd8113371dcbec9183bae48b981fb62db33b98a27fc6cf8bf40a"></a>

#### `loop`

Wrap into the half-open interval [0, duration).

## Typedef

<a name="animation_8hpp_1a8e28551c02117581900ff66fd237a67a"></a>

### `animation_time`

```cpp
using atlas::ui_content::animation_time = std::chrono::nanoseconds
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/ui_content/include/atlas/ui_content/animation.hpp#L13)

Integral elapsed time supplied by the host.

<a name="instance_8hpp_1aa2cc49b9cfad6e6c2c694287e19deae5"></a>

### `model_factory`

```cpp
using atlas::ui_content::model_factory = std::unique_ptr<mvvm::view_model> (*)(
   mvvm::runtime_limits, std::shared_ptr<std::pmr::memory_resource>, const diagnostics::services&)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/ui_content/include/atlas/ui_content/instance.hpp#L14)

Exact signature emitted by the existing ViewModel factory generator.

## Func

<a name="document_8hpp_1a6c205918cf8f859cc3db4ccfcf9ebfdc"></a>

### `parse_xml`

```cpp
document atlas::ui_content::parse_xml(xml_source source, const diagnostics::services &sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/ui_content/include/atlas/ui_content/document.hpp#L87)

Parse bounded, strict XML and validate document-local names and relationships.

<a name="document_8hpp_1a2b527c7f8c1f4c317b4175db8bbca74a"></a>

### `write_xml`

```cpp
std::string atlas::ui_content::write_xml(const document &source, const diagnostics::services &sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/ui_content/include/atlas/ui_content/document.hpp#L89)

Write canonical XML to bytes for the host's persistence boundary.

<a name="instance_8hpp_1a9afb2006a8447d876ba7e6b02cd5ef0b"></a>

### `load`

```cpp
document atlas::ui_content::load(assets::asset_ref source, const construction &options)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/ui_content/include/atlas/ui_content/instance.hpp#L38)

Acquire an authored UI document through a typed catalog mount.

