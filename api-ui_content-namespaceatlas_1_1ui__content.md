# atlas::ui_content

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/animation.hpp#L12)



- [atlas::ui_content::action_binding](api-ui_content-structatlas_1_1ui__content_1_1action__binding)

- [atlas::ui_content::animation_action_route](api-ui_content-structatlas_1_1ui__content_1_1animation__action__route)

- [atlas::ui_content::animation_channel](api-ui_content-structatlas_1_1ui__content_1_1animation__channel)

- [atlas::ui_content::animation_clip](api-ui_content-structatlas_1_1ui__content_1_1animation__clip)

- [atlas::ui_content::animation_event](api-ui_content-structatlas_1_1ui__content_1_1animation__event)

- [atlas::ui_content::animation_group_entry](api-ui_content-structatlas_1_1ui__content_1_1animation__group__entry)

- [atlas::ui_content::animation_handle](api-ui_content-structatlas_1_1ui__content_1_1animation__handle)

- [atlas::ui_content::animation_key](api-ui_content-structatlas_1_1ui__content_1_1animation__key)

- [atlas::ui_content::animation_marker](api-ui_content-structatlas_1_1ui__content_1_1animation__marker)

- [atlas::ui_content::animation_options](api-ui_content-structatlas_1_1ui__content_1_1animation__options)

- [atlas::ui_content::animation_pose](api-ui_content-structatlas_1_1ui__content_1_1animation__pose)

- [atlas::ui_content::animation_state_target](api-ui_content-structatlas_1_1ui__content_1_1animation__state__target)

- [atlas::ui_content::animation_track](api-ui_content-structatlas_1_1ui__content_1_1animation__track)

- [atlas::ui_content::animation_transition](api-ui_content-structatlas_1_1ui__content_1_1animation__transition)

- [atlas::ui_content::behavior](api-ui_content-structatlas_1_1ui__content_1_1behavior)

- [atlas::ui_content::construction](api-ui_content-structatlas_1_1ui__content_1_1construction)

- [atlas::ui_content::document](api-ui_content-structatlas_1_1ui__content_1_1document)

- [atlas::ui_content::element](api-ui_content-structatlas_1_1ui__content_1_1element)

- [atlas::ui_content::instance](api-ui_content-classatlas_1_1ui__content_1_1instance)

- [atlas::ui_content::material_instance](api-ui_content-structatlas_1_1ui__content_1_1material__instance)

- [atlas::ui_content::material_shader_source](api-ui_content-structatlas_1_1ui__content_1_1material__shader__source)

- [atlas::ui_content::material_template](api-ui_content-structatlas_1_1ui__content_1_1material__template)

- [atlas::ui_content::model_context](api-ui_content-structatlas_1_1ui__content_1_1model__context)

- [atlas::ui_content::prepared_dependency](api-ui_content-structatlas_1_1ui__content_1_1prepared__dependency)

- [atlas::ui_content::prepared_material](api-ui_content-structatlas_1_1ui__content_1_1prepared__material)

- [atlas::ui_content::prepared_material_record](api-ui_content-structatlas_1_1ui__content_1_1prepared__material__record)

- [atlas::ui_content::prepared_model](api-ui_content-structatlas_1_1ui__content_1_1prepared__model)

- [atlas::ui_content::prepared_model_record](api-ui_content-structatlas_1_1ui__content_1_1prepared__model__record)

- [atlas::ui_content::prepared_model_schema](api-ui_content-structatlas_1_1ui__content_1_1prepared__model__schema)

- [atlas::ui_content::prepared_view](api-ui_content-structatlas_1_1ui__content_1_1prepared__view)

- [atlas::ui_content::property_binding](api-ui_content-structatlas_1_1ui__content_1_1property__binding)

- [atlas::ui_content::sibling_boundary](api-ui_content-structatlas_1_1ui__content_1_1sibling__boundary)

- [atlas::ui_content::xml_source](api-ui_content-structatlas_1_1ui__content_1_1xml__source)

## Enum

<a name="animation_8hpp_1a48ba78766f9a4f86d524adf2ab18ed39"></a>

### `animation_curve`

```cpp
animation_curve
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/animation.hpp#L17)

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

<a name="animation_8hpp_1a48ba78766f9a4f86d524adf2ab18ed39a7ab93feeb36d98e584d10de2e2f68843"></a>

#### `cubic`

Bézier easing with fixed horizontal controls.

<a name="animation_8hpp_1a48ba78766f9a4f86d524adf2ab18ed39a2a2d595e6ed9a0b24f027f2b63b134d6"></a>

#### `spring`

Endpoint-normalized, critically damped response.

<a name="animation_8hpp_1ada164f19770c2cd8113371dcbec9183b"></a>

### `animation_repeat`

```cpp
animation_repeat
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/animation.hpp#L59)

Treatment of the terminal clip time.

<a name="animation_8hpp_1ada164f19770c2cd8113371dcbec9183bae2eff6c2dafd909df8508f891b385d88"></a>

#### `once`

Clamp to the terminal sample and signal completion.

<a name="animation_8hpp_1ada164f19770c2cd8113371dcbec9183bae48b981fb62db33b98a27fc6cf8bf40a"></a>

#### `loop`

Wrap to the starting endpoint.

<a name="animation_8hpp_1ada164f19770c2cd8113371dcbec9183baf0cf4f4cfa34a7e3895578bf072622b5"></a>

#### `ping_pong`

Alternate traversal directions.

<a name="animation_8hpp_1a7bf7f4693272d2f9f06c72de7a498f58"></a>

### `animation_group_order`

```cpp
animation_group_order
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/animation.hpp#L134)

Interpret delays from the group origin or the previous entry's end.

<a name="animation_8hpp_1a7bf7f4693272d2f9f06c72de7a498f58a48920c071f6a5c97ae3739be64630697"></a>

#### `parallel`

All entries use the same origin.

<a name="animation_8hpp_1a7bf7f4693272d2f9f06c72de7a498f58a6ec7489017b25b5fff20d353b6d2162e"></a>

#### `sequential`

Each entry follows the previous one.

<a name="animation_8hpp_1a9486aa5cd63c7c2ec8c658eb2a320d38"></a>

### `animation_event_kind`

```cpp
animation_event_kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/animation.hpp#L141)

Owner notifications delivered by draining the bounded event queue.

<a name="animation_8hpp_1a9486aa5cd63c7c2ec8c658eb2a320d38ab272bda9bf0c1cdcba614b5ed99c4d62"></a>

#### `marker`

Crossed a named point on the timeline.

<a name="animation_8hpp_1a9486aa5cd63c7c2ec8c658eb2a320d38aaa8fb77e57d1ca18d593e909729871fe"></a>

#### `completed`

Reached the final endpoint.

<a name="animation_8hpp_1a9486aa5cd63c7c2ec8c658eb2a320d38a38881e0a24039dc2621e1d6f86cb71f7"></a>

#### `cancelled`

Explicitly retired before its terminal sample.

## Typedef

<a name="animation_8hpp_1a8e28551c02117581900ff66fd237a67a"></a>

### `animation_time`

```cpp
using atlas::ui_content::animation_time = std::chrono::nanoseconds
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/animation.hpp#L14)

Integral elapsed time supplied by the host.

<a name="instance_8hpp_1aa2cc49b9cfad6e6c2c694287e19deae5"></a>

### `model_factory`

```cpp
using atlas::ui_content::model_factory = std::unique_ptr<mvvm::view_model> (*)(
   mvvm::runtime_limits, std::shared_ptr<std::pmr::memory_resource>, const diagnostics::services&)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/instance.hpp#L15)

Exact signature emitted by the existing ViewModel factory generator.

<a name="material_8hpp_1ace4d8f63a6fc9407d1a39c17aa105e33"></a>

### `material_document`

```cpp
using atlas::ui_content::material_document = std::variant<material_template, material_instance>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/material.hpp#L28)

XML v1 values.

## Func

<a name="document_8hpp_1a6c205918cf8f859cc3db4ccfcf9ebfdc"></a>

### `parse_xml`

```cpp
document atlas::ui_content::parse_xml(xml_source source, const diagnostics::services &sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/document.hpp#L88)

Parse bounded, strict XML and validate document-local names and relationships.

<a name="document_8hpp_1a2b527c7f8c1f4c317b4175db8bbca74a"></a>

### `write_xml`

```cpp
std::string atlas::ui_content::write_xml(const document &source, const diagnostics::services &sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/document.hpp#L90)

Write canonical XML to bytes for the host's persistence boundary.

<a name="instance_8hpp_1a9afb2006a8447d876ba7e6b02cd5ef0b"></a>

### `load`

```cpp
document atlas::ui_content::load(assets::asset_ref source, const construction &options)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/instance.hpp#L49)

Acquire an authored UI document through a typed catalog mount.

<a name="material_8hpp_1a712edb7eb5f07c714ef1923323e114ff"></a>

### `parse_material_xml`

```cpp
material_document atlas::ui_content::parse_material_xml(xml_source source, const diagnostics::services &sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/material.hpp#L31)

Parse a strict, versioned material template or override without storage access.

<a name="material_8hpp_1a2963abdd241c522a798b8bc6deb2fca4"></a>

### `write_material_xml`

```cpp
std::string atlas::ui_content::write_material_xml(const material_document &source, const diagnostics::services &sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/material.hpp#L34)

Produce canonical XML while retaining explicitly authored override values.

<a name="prepared_8hpp_1af8492906f26f0b571b63acf13a38dd8e"></a>

### `prepare_view`

```cpp
prepared_view atlas::ui_content::prepare_view(assets::asset_ref source, const construction &options)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/prepared.hpp#L42)

Prepare the current XML UI revision and its material closure from a catalog mount.

<a name="prepared_8hpp_1ac6a9d09fe4007c7c6c35ded8909e1f2d"></a>

### `encode_prepared`

```cpp
std::vector< std::byte > atlas::ui_content::encode_prepared(const prepared_view &source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/prepared.hpp#L44)

Encode the typed data as bounded, deterministic prepared bytes.

<a name="prepared_8hpp_1a7c3c1a81eb1830e1919bb958c747687f"></a>

### `decode_prepared`

```cpp
prepared_view atlas::ui_content::decode_prepared(std::span< const std::byte > bytes)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/prepared.hpp#L46)

Validate and decode a complete prepared payload without parsing XML.

<a name="prepared_8hpp_1a6782c5231d72a6a949631caec602eaca"></a>

### `load_prepared`

```cpp
prepared_view atlas::ui_content::load_prepared(assets::asset_ref source, const construction &options)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/prepared.hpp#L48)

Read a prepared UI record through the current storage mount.

<a name="prepared_8hpp_1a7f3f83b7b955e213401a5163854379eb"></a>

### `build_prepared`

```cpp
std::unique_ptr< instance > atlas::ui_content::build_prepared(const prepared_view &source, const construction &options)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/prepared.hpp#L50)

Check mounted revisions and construct a private runtime instance.

