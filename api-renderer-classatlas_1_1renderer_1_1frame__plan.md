# atlas::renderer::frame_plan

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/801c6e5833015b6fc776b0da58775568d18abeeb/libs/renderer/include/atlas/renderer/passes.hpp#L130)

Deep immutable snapshot, shareable between CPU preparation and submission.

## Public Func

<a name="classatlas_1_1renderer_1_1frame__plan_1a837c672d2d5b98c63876425347373077"></a>

### `frame_plan`

```cpp
atlas::renderer::frame_plan::frame_plan(std::span< const pass_description > passes)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/801c6e5833015b6fc776b0da58775568d18abeeb/libs/renderer/include/atlas/renderer/passes.hpp#L133)

Copy all nested data.

<a name="classatlas_1_1renderer_1_1frame__plan_1a79fa7227844650d6a1b8acb1457fb6dc"></a>

### `passes`

```cpp
std::span< const pass_description > atlas::renderer::frame_plan::passes() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/801c6e5833015b6fc776b0da58775568d18abeeb/libs/renderer/include/atlas/renderer/passes.hpp#L134)

Borrow immutable pass values.

