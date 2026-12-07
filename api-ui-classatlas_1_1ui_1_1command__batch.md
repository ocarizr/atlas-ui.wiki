# atlas::ui::command_batch

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/9bc7d4b120a2473cf908a4eab90f7fbf7b2b0c38/libs/ui/include/atlas/ui/commands.hpp#L125)

Owned immutable batch; const reads may run concurrently after safe publication.

## Public Func

<a name="classatlas_1_1ui_1_1command__batch_1a1fa94cbc02f2005d11b821f64d13b248"></a>

### `frame`

```cpp
std::uint64_t atlas::ui::command_batch::frame() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9bc7d4b120a2473cf908a4eab90f7fbf7b2b0c38/libs/ui/include/atlas/ui/commands.hpp#L128)

Zero on a moved-from batch.

<a name="classatlas_1_1ui_1_1command__batch_1a5743b198fd4061f492310db717c2eb8e"></a>

### `ordinal`

```cpp
std::uint32_t atlas::ui::command_batch::ordinal() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9bc7d4b120a2473cf908a4eab90f7fbf7b2b0c38/libs/ui/include/atlas/ui/commands.hpp#L129)

One-based sync-boundary identity within the frame.

<a name="classatlas_1_1ui_1_1command__batch_1a3a6a0f12d920124ca72aa91990d41d58"></a>

### `session`

```cpp
std::uint64_t atlas::ui::command_batch::session() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9bc7d4b120a2473cf908a4eab90f7fbf7b2b0c38/libs/ui/include/atlas/ui/commands.hpp#L130)

Owning tree identity, or zero for unbound packets.

<a name="classatlas_1_1ui_1_1command__batch_1aed63eecf404a14487af3aa69d23aa4be"></a>

### `writes`

```cpp
std::span< const property_write > atlas::ui::command_batch::writes() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9bc7d4b120a2473cf908a4eab90f7fbf7b2b0c38/libs/ui/include/atlas/ui/commands.hpp#L132)

Winners in original sequence order.

<a name="classatlas_1_1ui_1_1command__batch_1a145095ae71c4a14ac91ac0996c2fc7f5"></a>

### `conflicts`

```cpp
std::span< const command_conflict > atlas::ui::command_batch::conflicts() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9bc7d4b120a2473cf908a4eab90f7fbf7b2b0c38/libs/ui/include/atlas/ui/commands.hpp#L133)

Sorted by winning sequence.

