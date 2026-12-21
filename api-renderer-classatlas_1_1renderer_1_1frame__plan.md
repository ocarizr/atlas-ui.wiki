# atlas::renderer::frame_plan

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/renderer/include/atlas/renderer/passes.hpp#L164)

Immutable snapshot with allocation-free shared-owner copies.

Construction copies mutable caller descriptions and nested draws once. Reuse this snapshot for unchanged content instead of reconstructing it. Handles remain non-owning identities; copying a snapshot does not retain GPU resources or make released handles valid.

## Public Func

<a name="classatlas_1_1renderer_1_1frame__plan_1a837c672d2d5b98c63876425347373077"></a>

### `frame_plan`

```cpp
atlas::renderer::frame_plan::frame_plan(std::span< const pass_description > passes)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/renderer/include/atlas/renderer/passes.hpp#L171)

Deep-copy pass descriptions so later caller mutations cannot change this snapshot.

- **std::invalid_argument**: If the pass sequence is empty.

<a name="classatlas_1_1renderer_1_1frame__plan_1a79fa7227844650d6a1b8acb1457fb6dc"></a>

### `passes`

```cpp
std::span< const pass_description > atlas::renderer::frame_plan::passes() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/renderer/include/atlas/renderer/passes.hpp#L173)

Borrow immutable values while at least one owner of this snapshot remains alive.

