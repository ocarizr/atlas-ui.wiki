# atlas::ui::command_conflict

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/ui/include/atlas/ui/commands.hpp#L103)

A repeated frame-local write; last-writer fallback remains an unresolved warning.

## Public Attrib

<a name="structatlas_1_1ui_1_1command__conflict_1a971d1f774892862b271d3ec76159c0f1"></a>

### `previous`

```cpp
property_write atlas::ui::command_conflict::previous
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/ui/include/atlas/ui/commands.hpp#L105)

Immediately preceding write to this key in frame order.

<a name="structatlas_1_1ui_1_1command__conflict_1a024ab96860f5e5312923d9777f1ba99b"></a>

### `replacement`

```cpp
property_write atlas::ui::command_conflict::replacement
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/ui/include/atlas/ui/commands.hpp#L106)

Last write, selected for the current batch.

<a name="structatlas_1_1ui_1_1command__conflict_1aa20323e18d4343ac8e12706d68ec9701"></a>

### `writes_this_frame`

```cpp
std::size_t atlas::ui::command_conflict::writes_this_frame = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/ui/include/atlas/ui/commands.hpp#L107)

Includes identical writes and earlier sealed batches.

