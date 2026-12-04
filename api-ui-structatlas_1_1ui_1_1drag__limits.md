# atlas::ui::drag_limits

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/ui/include/atlas/ui/drag_drop.hpp#L149)

Shared window metadata bounds, independent of each input owner's callback budget.

## Public Attrib

<a name="structatlas_1_1ui_1_1drag__limits_1aec7df8db027fdd039071189d64fe0e6b"></a>

### `max_views`

```cpp
std::size_t atlas::ui::drag_limits::max_views = 64
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/ui/include/atlas/ui/drag_drop.hpp#L151)

Simultaneously admitted input contexts.

<a name="structatlas_1_1ui_1_1drag__limits_1a07f91479d9b97e9cd833c51c5fd2d9a3"></a>

### `max_queries`

```cpp
std::size_t atlas::ui::drag_limits::max_queries = 65536
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/ui/include/atlas/ui/drag_drop.hpp#L152)

Candidate/policy visits per domain frame.

