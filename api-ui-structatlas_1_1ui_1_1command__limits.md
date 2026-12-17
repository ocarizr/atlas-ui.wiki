# atlas::ui::command_limits

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/ui/include/atlas/ui/commands.hpp#L124)

Explicit work bounds, independent of logger delivery/retention policy.

## Public Attrib

<a name="structatlas_1_1ui_1_1command__limits_1a4a853eb4b9d27892d2623d3a0d173d60"></a>

### `max_commands`

```cpp
std::size_t atlas::ui::command_limits::max_commands =
4096
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/ui/include/atlas/ui/commands.hpp#L126)

Total raw writes admitted per frame, including sealed ones.

<a name="structatlas_1_1ui_1_1command__limits_1a4174b4ef83db7724392ddd86b51b6ad7"></a>

### `max_batches`

```cpp
std::uint32_t atlas::ui::command_limits::max_batches = 32
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/ui/include/atlas/ui/commands.hpp#L128)

Maximum sync-boundary batches per frame.

<a name="structatlas_1_1ui_1_1command__limits_1a38f9b7832e6f4adade712867ed8e6f53"></a>

### `max_warning_details`

```cpp
std::size_t atlas::ui::command_limits::max_warning_details = 4
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/ui/include/atlas/ui/commands.hpp#L129)

Per-batch details; zero retains only the summary.

