# atlas::ui::layout_statistics

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui/include/atlas/ui/layout_engine.hpp#L24)

Observations of the latest calculation.

## Public Attrib

<a name="structatlas_1_1ui_1_1layout__statistics_1a95380a715d2a74af371e47b502e7bc93"></a>

### `measured_nodes`

```cpp
std::size_t atlas::ui::layout_statistics::measured_nodes = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui/include/atlas/ui/layout_engine.hpp#L26)

Nodes measured after exact cache comparison.

<a name="structatlas_1_1ui_1_1layout__statistics_1ad894b1734d5e03837984633994f777a1"></a>

### `arranged_nodes`

```cpp
std::size_t atlas::ui::layout_statistics::arranged_nodes = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui/include/atlas/ui/layout_engine.hpp#L27)

Nodes assigned rectangles.

<a name="structatlas_1_1ui_1_1layout__statistics_1acb92a1082f0888600a45aa5799afeeca"></a>

### `cached_roots`

```cpp
std::size_t atlas::ui::layout_statistics::cached_roots = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui/include/atlas/ui/layout_engine.hpp#L28)

Roots reused without numeric layout work.

<a name="structatlas_1_1ui_1_1layout__statistics_1a6deee59e459343c03ac730599616dc97"></a>

### `admitted_jobs`

```cpp
std::size_t atlas::ui::layout_statistics::admitted_jobs = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui/include/atlas/ui/layout_engine.hpp#L29)

Accepted jobs across both joined phases.

<a name="structatlas_1_1ui_1_1layout__statistics_1aa637aa2b5157505454ead190fab819d7"></a>

### `failed`

```cpp
bool atlas::ui::layout_statistics::failed = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui/include/atlas/ui/layout_engine.hpp#L30)

No partial result was returned.

<a name="structatlas_1_1ui_1_1layout__statistics_1a5abb87784c247793a2716d97893e33dd"></a>

### `subtree_ranges`

```cpp
std::size_t atlas::ui::layout_statistics::subtree_ranges = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui/include/atlas/ui/layout_engine.hpp#L31)

Disjoint measurement ranges in a single changed root.

<a name="structatlas_1_1ui_1_1layout__statistics_1a2351d4e526f2e589f458cb2601639839"></a>

### `subtree_nodes`

```cpp
std::size_t atlas::ui::layout_statistics::subtree_nodes = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui/include/atlas/ui/layout_engine.hpp#L32)

Nodes measured by those ranges before ancestor reduction.

<a name="structatlas_1_1ui_1_1layout__statistics_1a50e45c6d59560564bf7f4854743a8c3a"></a>

### `scheduling_bytes`

```cpp
std::size_t atlas::ui::layout_statistics::scheduling_bytes = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui/include/atlas/ui/layout_engine.hpp#L33)

Requested planner capacity; excludes scheduler/outputs.

