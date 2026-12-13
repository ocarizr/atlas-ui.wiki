# atlas::asset_bundles::payload

[Library index](library-asset_bundles)

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L21)

One borrowed generation in the exact root closure, stable throughout the call.

## Public Attrib

<a name="structatlas_1_1asset__bundles_1_1payload_1aed4ebb7005225ff885b9784d2d985022"></a>

### `source`

```cpp
assets::asset_ref atlas::asset_bundles::payload::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L23)

Typed catalog identity.

<a name="structatlas_1_1asset__bundles_1_1payload_1ac5b2f7eeb367d373f536126918f43cc0"></a>

### `revision`

```cpp
std::uint64_t atlas::asset_bundles::payload::revision
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L24)

Expected authored revision.

<a name="structatlas_1_1asset__bundles_1_1payload_1a8f7900125985fdb218c6cfd9e09ce981"></a>

### `bytes`

```cpp
std::span<const std::byte> atlas::asset_bundles::payload::bytes
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L25)

Original or prepared logical bytes.

<a name="structatlas_1_1asset__bundles_1_1payload_1aaecdd2bc47c2556f4dbef68053999dad"></a>

### `context`

```cpp
std::string_view atlas::asset_bundles::payload::context {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L26)

Placement key, compared bytewise.

<a name="structatlas_1_1asset__bundles_1_1payload_1adc7bc30de721cdae79da027201d112ba"></a>

### `form`

```cpp
representation atlas::asset_bundles::payload::form = representation::original
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L27)

Stored representation before encoding.

