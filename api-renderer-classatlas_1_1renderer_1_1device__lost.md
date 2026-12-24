# atlas::renderer::device_lost

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer/include/atlas/renderer/renderer.hpp#L62)

Typed fail-stop error: reconstruct the complete graphics domain or stop the application.

## Public Func

<a name="classatlas_1_1renderer_1_1device__lost_1a24ec4d9f223c2f3fb8f2fa7c939c12b2"></a>

### `device_lost`

```cpp
atlas::renderer::device_lost::device_lost(device_status status, const char *operation)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer/include/atlas/renderer/renderer.hpp#L65)

Preserve loss classification and operation context.

<a name="classatlas_1_1renderer_1_1device__lost_1a65173da5599520eff285203869838174"></a>

### `status`

```cpp
device_status atlas::renderer::device_lost::status() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer/include/atlas/renderer/renderer.hpp#L68)

Observe the original terminal reason.

