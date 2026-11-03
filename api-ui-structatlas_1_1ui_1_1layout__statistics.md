# atlas::ui::layout_statistics

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/9c3e71bfb9d8d0d43e870465ae31b90524a7b7c4/libs/ui/include/atlas/ui/layout_engine.hpp#L21)

Observations of the latest calculation.

## Public Attrib

<a name="structatlas_1_1ui_1_1layout__statistics_1a95380a715d2a74af371e47b502e7bc93"></a>

### `measured_nodes`

```cpp
std::size_t atlas::ui::layout_statistics::measured_nodes = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c3e71bfb9d8d0d43e870465ae31b90524a7b7c4/libs/ui/include/atlas/ui/layout_engine.hpp#L23)

Nodes measured after exact cache comparison.

<a name="structatlas_1_1ui_1_1layout__statistics_1ad894b1734d5e03837984633994f777a1"></a>

### `arranged_nodes`

```cpp
std::size_t atlas::ui::layout_statistics::arranged_nodes = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c3e71bfb9d8d0d43e870465ae31b90524a7b7c4/libs/ui/include/atlas/ui/layout_engine.hpp#L24)

Nodes assigned rectangles.

<a name="structatlas_1_1ui_1_1layout__statistics_1acb92a1082f0888600a45aa5799afeeca"></a>

### `cached_roots`

```cpp
std::size_t atlas::ui::layout_statistics::cached_roots = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c3e71bfb9d8d0d43e870465ae31b90524a7b7c4/libs/ui/include/atlas/ui/layout_engine.hpp#L25)

Roots reused without numeric layout work.

<a name="structatlas_1_1ui_1_1layout__statistics_1a6deee59e459343c03ac730599616dc97"></a>

### `admitted_jobs`

```cpp
std::size_t atlas::ui::layout_statistics::admitted_jobs = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c3e71bfb9d8d0d43e870465ae31b90524a7b7c4/libs/ui/include/atlas/ui/layout_engine.hpp#L26)

Accepted jobs across both joined phases.

<a name="structatlas_1_1ui_1_1layout__statistics_1aa637aa2b5157505454ead190fab819d7"></a>

### `failed`

```cpp
bool atlas::ui::layout_statistics::failed = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c3e71bfb9d8d0d43e870465ae31b90524a7b7c4/libs/ui/include/atlas/ui/layout_engine.hpp#L27)

No partial result was returned.

