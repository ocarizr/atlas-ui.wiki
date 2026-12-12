# atlas::ui::paint_statistics

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/c61f8e273a56b230da25ed691ba9447efa1357a2/libs/ui/include/atlas/ui/paint_engine.hpp#L46)

Last owner-thread calculation observations.

## Public Attrib

<a name="structatlas_1_1ui_1_1paint__statistics_1a4ccbd730d3f21b61fb5fb55eb8b2cc13"></a>

### `visited_nodes`

```cpp
std::size_t atlas::ui::paint_statistics::visited_nodes = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c61f8e273a56b230da25ed691ba9447efa1357a2/libs/ui/include/atlas/ui/paint_engine.hpp#L48)

Prepared hierarchy size.

<a name="structatlas_1_1ui_1_1paint__statistics_1ae3aff90103b2b4ed5f899a7ba8d21a03"></a>

### `quads`

```cpp
std::size_t atlas::ui::paint_statistics::quads = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c61f8e273a56b230da25ed691ba9447efa1357a2/libs/ui/include/atlas/ui/paint_engine.hpp#L49)

Nonempty visible rectangle count.

<a name="structatlas_1_1ui_1_1paint__statistics_1a682419ef2a0917f6a5c0ef8ca5cda792"></a>

### `admitted_jobs`

```cpp
std::size_t atlas::ui::paint_statistics::admitted_jobs = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c61f8e273a56b230da25ed691ba9447efa1357a2/libs/ui/include/atlas/ui/paint_engine.hpp#L50)

Accepted tasks, including the attached root.

<a name="structatlas_1_1ui_1_1paint__statistics_1af633cb4a53102269d61d1151db035877"></a>

### `failed`

```cpp
bool atlas::ui::paint_statistics::failed = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c61f8e273a56b230da25ed691ba9447efa1357a2/libs/ui/include/atlas/ui/paint_engine.hpp#L51)

Calculation returned no partial packet.

