# atlas::ui_content

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui_content/include/atlas/ui_content/document.hpp#L10)



- [atlas::ui_content::action_binding](api-ui_content-structatlas_1_1ui__content_1_1action__binding)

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

## Typedef

<a name="instance_8hpp_1aa2cc49b9cfad6e6c2c694287e19deae5"></a>

### `model_factory`

```cpp
using atlas::ui_content::model_factory = std::unique_ptr<mvvm::view_model> (*)(
   mvvm::runtime_limits, std::shared_ptr<std::pmr::memory_resource>, const diagnostics::services&)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui_content/include/atlas/ui_content/instance.hpp#L13)

Exact signature emitted by the existing ViewModel factory generator.

## Func

<a name="document_8hpp_1a6c205918cf8f859cc3db4ccfcf9ebfdc"></a>

### `parse_xml`

```cpp
document atlas::ui_content::parse_xml(xml_source source, const diagnostics::services &sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui_content/include/atlas/ui_content/document.hpp#L86)

Parse bounded, strict XML and validate document-local names and relationships.

<a name="document_8hpp_1a2b527c7f8c1f4c317b4175db8bbca74a"></a>

### `write_xml`

```cpp
std::string atlas::ui_content::write_xml(const document &source, const diagnostics::services &sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui_content/include/atlas/ui_content/document.hpp#L88)

Write canonical XML to bytes for the host's persistence boundary.

<a name="instance_8hpp_1a9afb2006a8447d876ba7e6b02cd5ef0b"></a>

### `load`

```cpp
document atlas::ui_content::load(assets::asset_ref source, const construction &options)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui_content/include/atlas/ui_content/instance.hpp#L36)

Acquire an authored UI document through a typed catalog mount.

