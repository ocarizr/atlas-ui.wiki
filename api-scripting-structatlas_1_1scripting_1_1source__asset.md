# atlas::scripting::source_asset

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/f39a702508a6bac18fd36c3edc89a5a91ff18337/libs/scripting/include/atlas/scripting/domain.hpp#L12)

Immutable revision supplied by an external catalog/streamer; no file access is implied.

## Public Attrib

<a name="structatlas_1_1scripting_1_1source__asset_1af84e2fbcdc8446d6fe11f378d192dfbb"></a>

### `identity`

```cpp
std::string atlas::scripting::source_asset::identity
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f39a702508a6bac18fd36c3edc89a5a91ff18337/libs/scripting/include/atlas/scripting/domain.hpp#L14)

Stable catalog identity within the domain.

<a name="structatlas_1_1scripting_1_1source__asset_1af8290f7870b705b195d0f74de54704ae"></a>

### `revision`

```cpp
std::uint64_t atlas::scripting::source_asset::revision = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f39a702508a6bac18fd36c3edc89a5a91ff18337/libs/scripting/include/atlas/scripting/domain.hpp#L15)

Strictly increasing nonzero revision per identity.

<a name="structatlas_1_1scripting_1_1source__asset_1ab335f04ae7dd07ed0056d8a557cb293b"></a>

### `source_name`

```cpp
std::string atlas::scripting::source_asset::source_name
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f39a702508a6bac18fd36c3edc89a5a91ff18337/libs/scripting/include/atlas/scripting/domain.hpp#L16)

Stable authoring path prefixed with Lua's file marker.

<a name="structatlas_1_1scripting_1_1source__asset_1a89ecb52d17e069107dfb148cccbc4ddd"></a>

### `text`

```cpp
std::string atlas::scripting::source_asset::text
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f39a702508a6bac18fd36c3edc89a5a91ff18337/libs/scripting/include/atlas/scripting/domain.hpp#L17)

Owned text bytes supplied by the storage boundary.

