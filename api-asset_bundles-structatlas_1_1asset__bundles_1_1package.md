# atlas::asset_bundles::package

[Library index](library-asset_bundles)

[Source](https://github.com/ocarizr/atlas-ui/blob/68692d476ffb6746119abb870a60673f06bfaeed/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L46)

Complete value owned by the caller after successful validation.

## Public Attrib

<a name="structatlas_1_1asset__bundles_1_1package_1a805a4b11a05e334dfb38a9630d11142a"></a>

### `manifest`

```cpp
buffer atlas::asset_bundles::package::manifest
```

[Source](https://github.com/ocarizr/atlas-ui/blob/68692d476ffb6746119abb870a60673f06bfaeed/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L48)

Single binary route index.

<a name="structatlas_1_1asset__bundles_1_1package_1afb1965040628f688292d7adc48d406f2"></a>

### `members`

```cpp
std::vector<member> atlas::asset_bundles::package::members
```

[Source](https://github.com/ocarizr/atlas-ui/blob/68692d476ffb6746119abb870a60673f06bfaeed/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L49)

Files ordered by member ID.

## Public Func

<a name="structatlas_1_1asset__bundles_1_1package_1ab322e3ed067c3a0d461e509a2ac2de17"></a>

### `operator==`

```cpp
bool atlas::asset_bundles::package::operator==(const package &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/68692d476ffb6746119abb870a60673f06bfaeed/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L50)

Exact build equality.

