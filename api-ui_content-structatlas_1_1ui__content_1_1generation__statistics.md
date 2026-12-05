# atlas::ui_content::generation_statistics

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/04f54e94794f83d9316894f866ff911998a126c1/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L37)

Last successful logical and realized publication, independent from source-model state.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1generation__statistics_1a6ea06e6d370f267eb6a0041edd579143"></a>

### `logical`

```cpp
std::size_t atlas::ui_content::generation_statistics::logical = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/04f54e94794f83d9316894f866ff911998a126c1/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L39)

Logical capacity including explicit absent cells.

<a name="structatlas_1_1ui__content_1_1generation__statistics_1a7a5217fa6d2f040f2703eb3edeb37a47"></a>

### `first`

```cpp
std::size_t atlas::ui_content::generation_statistics::first = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/04f54e94794f83d9316894f866ff911998a126c1/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L40)

First realized logical cell, or zero for an empty window.

<a name="structatlas_1_1ui__content_1_1generation__statistics_1a79bde30808b83e4a77a75260bf359cfd"></a>

### `realized`

```cpp
std::size_t atlas::ui_content::generation_statistics::realized = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/04f54e94794f83d9316894f866ff911998a126c1/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L41)

Current entry roots, excluding geometry wrappers.

<a name="structatlas_1_1ui__content_1_1generation__statistics_1acc017aeecc6cd90d01f47baee6e90c6e"></a>

### `offset`

```cpp
float atlas::ui_content::generation_statistics::offset = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/04f54e94794f83d9316894f866ff911998a126c1/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L42)

Published vertical logical scroll offset.

<a name="structatlas_1_1ui__content_1_1generation__statistics_1a980d9ebb0428d18a9a2586ff7b536dc9"></a>

### `extent`

```cpp
float atlas::ui_content::generation_statistics::extent = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/04f54e94794f83d9316894f866ff911998a126c1/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L43)

Complete vertical logical extent for a virtual host.

