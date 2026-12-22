# atlas::renderer::device_status

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/renderer/include/atlas/renderer/renderer.hpp#L50)

Platform-neutral loss status; native_code preserves diagnostic bits without SDK types.

## Public Attrib

<a name="structatlas_1_1renderer_1_1device__status_1a53ed320ed261910884ee1055dc05631e"></a>

### `condition`

```cpp
device_condition atlas::renderer::device_status::condition = device_condition::healthy
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/renderer/include/atlas/renderer/renderer.hpp#L52)

Current native health.

<a name="structatlas_1_1renderer_1_1device__status_1aea31bf21384843a93e835af1f14b0ec9"></a>

### `native_code`

```cpp
std::uint32_t atlas::renderer::device_status::native_code = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/renderer/include/atlas/renderer/renderer.hpp#L53)

Zero for healthy; HRESULT bits on Windows.

## Public Func

<a name="structatlas_1_1renderer_1_1device__status_1a9f04420e0b010ad697c7eebf1dfa94d6"></a>

### `lost`

```cpp
bool atlas::renderer::device_status::lost() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/renderer/include/atlas/renderer/renderer.hpp#L55)

Terminal status.

