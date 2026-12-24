# atlas::streaming::full_read_request

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L87)

Read an entire typed asset within an explicit caller budget.

## Public Attrib

<a name="structatlas_1_1streaming_1_1full__read__request_1ad2ad18bc7f41c82f4542e78b2783263e"></a>

### `reference`

```cpp
assets::asset_ref atlas::streaming::full_read_request::reference
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L89)

Identity and expected type.

<a name="structatlas_1_1streaming_1_1full__read__request_1a77231452923dbeb76a876664c4935c1a"></a>

### `max_bytes`

```cpp
std::size_t atlas::streaming::full_read_request::max_bytes {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L90)

Inclusive byte ceiling; zero permits empty assets.

<a name="structatlas_1_1streaming_1_1full__read__request_1a76fb354f29549fa5e99ff879c3aaba53"></a>

### `expected_revision`

```cpp
std::uint64_t atlas::streaming::full_read_request::expected_revision {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L91)

Zero accepts the mounted revision.

