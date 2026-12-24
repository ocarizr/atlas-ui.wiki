# atlas::renderer::pixel_constant

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/passes.hpp#L70)

Reflected 32-bit float variable in the opt-in pixel b1 buffer.

## Public Attrib

<a name="structatlas_1_1renderer_1_1pixel__constant_1a565be85506bc0b488c936c92e4f153ec"></a>

### `name`

```cpp
std::string atlas::renderer::pixel_constant::name
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/passes.hpp#L72)

Authored HLSL variable.

<a name="structatlas_1_1renderer_1_1pixel__constant_1a7f1c6507d47cb87ddefab015331ffa53"></a>

### `byte_offset`

```cpp
std::uint32_t atlas::renderer::pixel_constant::byte_offset = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/passes.hpp#L73)

Offset in the packed constant buffer.

<a name="structatlas_1_1renderer_1_1pixel__constant_1a1de1d7d1c1ed633147598f987bb3b51c"></a>

### `components`

```cpp
std::uint32_t atlas::renderer::pixel_constant::components = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/passes.hpp#L74)

One scalar or up to four vector components.

<a name="structatlas_1_1renderer_1_1pixel__constant_1a5fe2905a964ce9bf766d2db7b7c759e2"></a>

### `vector`

```cpp
bool atlas::renderer::pixel_constant::vector = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/passes.hpp#L75)

Whether to qualify components with swizzles.

