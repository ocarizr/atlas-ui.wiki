# atlas::renderer::surface_options

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/2f82e8c27cfb02e58275ac6eb75dd462436e682e/libs/renderer/include/atlas/renderer/renderer.hpp#L98)

Bounded buffering for one native presentation surface.

## Public Attrib

<a name="structatlas_1_1renderer_1_1surface__options_1ab90a4d8c3a558794047ee79f533d46fa"></a>

### `frame_count`

```cpp
std::uint32_t atlas::renderer::surface_options::frame_count = 2
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2f82e8c27cfb02e58275ac6eb75dd462436e682e/libs/renderer/include/atlas/renderer/renderer.hpp#L100)

Two or three independently fenced frame slots.

<a name="structatlas_1_1renderer_1_1surface__options_1a7f7e177103f63268d4c56b5294daea93"></a>

### `vsync`

```cpp
bool atlas::renderer::surface_options::vsync = true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2f82e8c27cfb02e58275ac6eb75dd462436e682e/libs/renderer/include/atlas/renderer/renderer.hpp#L101)

Synchronize presentation to display refresh.

## Public Func

<a name="structatlas_1_1renderer_1_1surface__options_1a402a098d92e1b927007ddd613c3ca9f7"></a>

### `validate`

```cpp
void atlas::renderer::surface_options::validate() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2f82e8c27cfb02e58275ac6eb75dd462436e682e/libs/renderer/include/atlas/renderer/renderer.hpp#L102)

Reject unsupported frame counts.

