# atlas::streaming::read_request

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L97)

Exact asset-relative byte range; oversized or overflowing reads are rejected.

## Public Attrib

<a name="structatlas_1_1streaming_1_1read__request_1a515951ff5df1cdb69d5e76edbf39ecb7"></a>

### `asset_id`

```cpp
std::string atlas::streaming::read_request::asset_id
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L100)

Logical catalog key; consumers do not receive a physical file path.

<a name="structatlas_1_1streaming_1_1read__request_1ac445c1aa1b5e5b02cbbac7385842492c"></a>

### `offset`

```cpp
std::uint64_t atlas::streaming::read_request::offset
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L102)

Asset-relative byte offset validated against source size and integer overflow.

<a name="structatlas_1_1streaming_1_1read__request_1a68d0567e3073da50926f638a359e12fe"></a>

### `size`

```cpp
std::size_t atlas::streaming::read_request::size
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L104)

Exact byte count requested; partial data is not published.

