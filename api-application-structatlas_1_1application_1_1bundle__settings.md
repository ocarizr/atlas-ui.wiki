# atlas::application::bundle_settings

[Library index](library-application)

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/application/include/atlas/application/bundle_settings.hpp#L13)

Public packaging policy associated with a project.

## Public Attrib

<a name="structatlas_1_1application_1_1bundle__settings_1ac186ff80e40b723bfc35679a83ba6114"></a>

### `algorithm`

```cpp
asset_crypto::suite atlas::application::bundle_settings::algorithm = asset_crypto::suite::none
```

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/application/include/atlas/application/bundle_settings.hpp#L16)

Required package-wide authenticated encryption suite.

<a name="structatlas_1_1application_1_1bundle__settings_1a4d0a77475d1a18e9096fbd41cac7c796"></a>

### `default_key`

```cpp
asset_crypto::key_id atlas::application::bundle_settings::default_key {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/application/include/atlas/application/bundle_settings.hpp#L18)

Default immutable credential version.

<a name="structatlas_1_1application_1_1bundle__settings_1aa99b472335ecaf1fe14f825a4558c544"></a>

### `type_keys`

```cpp
std::map<assets::asset_type, asset_crypto::key_id> atlas::application::bundle_settings::type_keys {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/application/include/atlas/application/bundle_settings.hpp#L20)

Optional credential version overrides by authored asset type.

## Public Func

<a name="structatlas_1_1application_1_1bundle__settings_1a323defc39ae7c6d432e679bac93301b0"></a>

### `operator==`

```cpp
bool atlas::application::bundle_settings::operator==(const bundle_settings &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/application/include/atlas/application/bundle_settings.hpp#L22)

Compare all persisted policy fields.

