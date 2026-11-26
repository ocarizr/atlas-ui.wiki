# atlas::renderer::texture_description

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/5c07384a6b7cfe6d12b67ce0882121deaa98009b/libs/renderer/include/atlas/renderer/resources.hpp#L77)

2D allocation with a contiguous mip chain starting at the base extent.

## Public Attrib

<a name="structatlas_1_1renderer_1_1texture__description_1ab1b5e6f95dedfe9998668ff50567332e"></a>

### `width`

```cpp
std::uint32_t atlas::renderer::texture_description::width = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5c07384a6b7cfe6d12b67ce0882121deaa98009b/libs/renderer/include/atlas/renderer/resources.hpp#L79)

Pixel width in [1, 16384].

<a name="structatlas_1_1renderer_1_1texture__description_1a9bfced2606bce6fc081c7f06663804a1"></a>

### `height`

```cpp
std::uint32_t atlas::renderer::texture_description::height = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5c07384a6b7cfe6d12b67ce0882121deaa98009b/libs/renderer/include/atlas/renderer/resources.hpp#L80)

Pixel height in [1, 16384].

<a name="structatlas_1_1renderer_1_1texture__description_1a53a13bd0542432aad692780e621b6889"></a>

### `role`

```cpp
texture_role atlas::renderer::texture_description::role = texture_role::sampled
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5c07384a6b7cfe6d12b67ce0882121deaa98009b/libs/renderer/include/atlas/renderer/resources.hpp#L81)

Immutable attachment capability.

<a name="structatlas_1_1renderer_1_1texture__description_1a4f669613639bcb5fa7b960d4648dae8a"></a>

### `format`

```cpp
texture_format atlas::renderer::texture_description::format = texture_format::automatic
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5c07384a6b7cfe6d12b67ce0882121deaa98009b/libs/renderer/include/atlas/renderer/resources.hpp#L82)

Defaults follow the resource role.

<a name="structatlas_1_1renderer_1_1texture__description_1a4283e45dbd6052eeffd9dfeb2b8b70bf"></a>

### `mip_levels`

```cpp
std::uint16_t atlas::renderer::texture_description::mip_levels = 1
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5c07384a6b7cfe6d12b67ce0882121deaa98009b/libs/renderer/include/atlas/renderer/resources.hpp#L83)

Sampled textures may include more than one level.

## Public Func

<a name="structatlas_1_1renderer_1_1texture__description_1a9f425dd07509ddaa974ad5bacd4f628f"></a>

### `validate`

```cpp
void atlas::renderer::texture_description::validate() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5c07384a6b7cfe6d12b67ce0882121deaa98009b/libs/renderer/include/atlas/renderer/resources.hpp#L84)

Check extent, format/role compatibility and chain length.

<a name="structatlas_1_1renderer_1_1texture__description_1a05ab4b3ea0a29ddd9ec387caa154d254"></a>

### `resolved_format`

```cpp
texture_format atlas::renderer::texture_description::resolved_format() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5c07384a6b7cfe6d12b67ce0882121deaa98009b/libs/renderer/include/atlas/renderer/resources.hpp#L85)

Resolve the role-dependent default.

<a name="structatlas_1_1renderer_1_1texture__description_1a6490716f624c5113d55afc52aba83e18"></a>

### `payload_size`

```cpp
std::size_t atlas::renderer::texture_description::payload_size() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5c07384a6b7cfe6d12b67ce0882121deaa98009b/libs/renderer/include/atlas/renderer/resources.hpp#L86)

Tight bytes across all mip levels, after validation.

