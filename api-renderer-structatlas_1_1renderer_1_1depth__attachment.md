# atlas::renderer::depth_attachment

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/renderer/include/atlas/renderer/passes.hpp#L128)

Optional D32 attachment matching the color extent.

## Public Attrib

<a name="structatlas_1_1renderer_1_1depth__attachment_1a5370dc772cb25579ecae90a56bc22fab"></a>

### `target`

```cpp
texture_handle atlas::renderer::depth_attachment::target
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/renderer/include/atlas/renderer/passes.hpp#L130)

Must have depth_target role.

<a name="structatlas_1_1renderer_1_1depth__attachment_1af80572343c337bf2772f7219b25294aa"></a>

### `load`

```cpp
load_action atlas::renderer::depth_attachment::load = load_action::clear
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/renderer/include/atlas/renderer/passes.hpp#L131)

Initialization policy.

<a name="structatlas_1_1renderer_1_1depth__attachment_1ac0e75c9b17b3ad3df06b20550ac479d4"></a>

### `clear_depth`

```cpp
float atlas::renderer::depth_attachment::clear_depth = 1
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/renderer/include/atlas/renderer/passes.hpp#L132)

Finite value in [0,1].

<a name="structatlas_1_1renderer_1_1depth__attachment_1a810b479931148a976356fc38563dc9a0"></a>

### `store`

```cpp
store_action atlas::renderer::depth_attachment::store = store_action::store
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/renderer/include/atlas/renderer/passes.hpp#L133)

Visibility to subsequent passes.

