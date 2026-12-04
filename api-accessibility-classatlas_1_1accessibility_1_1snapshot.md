# atlas::accessibility::snapshot

[Library index](library-accessibility)

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/accessibility/include/atlas/accessibility/channel.hpp#L99)

Owned immutable version safe for concurrent native queries.

## Public Func

<a name="classatlas_1_1accessibility_1_1snapshot_1a25a77e2980fe7621816a2a3c06452a15"></a>

### `snapshot`

```cpp
atlas::accessibility::snapshot::snapshot(std::vector< node > nodes)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/accessibility/include/atlas/accessibility/channel.hpp#L102)

Adopt validated owner values.

<a name="classatlas_1_1accessibility_1_1snapshot_1a2a51c01ba7989cc68e17c1cb46dac2dc"></a>

### `nodes`

```cpp
std::span< const node > atlas::accessibility::snapshot::nodes() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/accessibility/include/atlas/accessibility/channel.hpp#L103)

Stable semantic order.

<a name="classatlas_1_1accessibility_1_1snapshot_1a3faf8c22b625420d9fec33cb3f65f7db"></a>

### `find`

```cpp
const node * atlas::accessibility::snapshot::find(identity id) const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/accessibility/include/atlas/accessibility/channel.hpp#L104)

Exact identity or null.

