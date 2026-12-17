# atlas::asset_bundles::payload

[Library index](library-asset_bundles)

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L23)

One borrowed generation in the exact root closure, stable throughout the call.

## Public Attrib

<a name="structatlas_1_1asset__bundles_1_1payload_1aed4ebb7005225ff885b9784d2d985022"></a>

### `source`

```cpp
assets::asset_ref atlas::asset_bundles::payload::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L25)

Typed catalog identity.

<a name="structatlas_1_1asset__bundles_1_1payload_1ac5b2f7eeb367d373f536126918f43cc0"></a>

### `revision`

```cpp
std::uint64_t atlas::asset_bundles::payload::revision
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L26)

Expected authored revision.

<a name="structatlas_1_1asset__bundles_1_1payload_1a8f7900125985fdb218c6cfd9e09ce981"></a>

### `bytes`

```cpp
std::span<const std::byte> atlas::asset_bundles::payload::bytes
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L27)

Original or prepared logical bytes.

<a name="structatlas_1_1asset__bundles_1_1payload_1aaecdd2bc47c2556f4dbef68053999dad"></a>

### `context`

```cpp
std::string_view atlas::asset_bundles::payload::context {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L28)

Placement key, compared bytewise.

<a name="structatlas_1_1asset__bundles_1_1payload_1adc7bc30de721cdae79da027201d112ba"></a>

### `form`

```cpp
representation atlas::asset_bundles::payload::form = representation::original
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L29)

Stored representation before encoding.

