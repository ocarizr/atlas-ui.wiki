# atlas::ui::virtual_list_statistics

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/virtual_list.hpp#L66)

Last successful publication accounting; source storage and user assets are separate.

## Public Attrib

<a name="structatlas_1_1ui_1_1virtual__list__statistics_1a4918c92d44f1979e7c9d0ffc6e317cb7"></a>

### `logical`

```cpp
std::size_t atlas::ui::virtual_list_statistics::logical = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/virtual_list.hpp#L68)

Source count; can greatly exceed tree capacity.

<a name="structatlas_1_1ui_1_1virtual__list__statistics_1a9ec91766f53486e229a241ed7686799b"></a>

### `realized`

```cpp
std::size_t atlas::ui::virtual_list_statistics::realized = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/virtual_list.hpp#L69)

Published row roots including overscan.

<a name="structatlas_1_1ui_1_1virtual__list__statistics_1adcb4169e8cbabfc615fd41c08ab03530"></a>

### `created`

```cpp
std::size_t atlas::ui::virtual_list_statistics::created = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/virtual_list.hpp#L70)

New bindings in the last publication.

<a name="structatlas_1_1ui_1_1virtual__list__statistics_1ae237d2e785a001f5839193fe48631204"></a>

### `reused`

```cpp
std::size_t atlas::ui::virtual_list_statistics::reused = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/virtual_list.hpp#L71)

Unchanged key/revision bindings retained without factory calls.

<a name="structatlas_1_1ui_1_1virtual__list__statistics_1a2b1ae3625f4f17c117e5c532e287e474"></a>

### `admitted_jobs`

```cpp
std::size_t atlas::ui::virtual_list_statistics::admitted_jobs = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/virtual_list.hpp#L72)

Joined metadata work, excluding later host layout/paint.

<a name="structatlas_1_1ui_1_1virtual__list__statistics_1af89d517bbc2d56d7daf5cbf8728f8e71"></a>

### `metadata_bytes`

```cpp
std::size_t atlas::ui::virtual_list_statistics::metadata_bytes = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/virtual_list.hpp#L73)

Reserved list row bookkeeping; excludes tree/input/source.

