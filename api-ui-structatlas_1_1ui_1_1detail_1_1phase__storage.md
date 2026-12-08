# atlas::ui::detail::phase_storage

[Library index](library-ui)

```cpp
template <typename T>
struct atlas::ui::detail::phase_storage
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui/include/atlas/ui/phase_results.hpp#L27)

Only the executing phase mutates this storage before publication.

## Public Attrib

<a name="structatlas_1_1ui_1_1detail_1_1phase__storage_1a266240162a052efb7f54d0b6cd09df02"></a>

### `memory`

```cpp
std::shared_ptr<std::pmr::memory_resource> atlas::ui::detail::phase_storage< T >::memory
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui/include/atlas/ui/phase_results.hpp#L37)

Outlives all values and container metadata.

<a name="structatlas_1_1ui_1_1detail_1_1phase__storage_1a1e46ec1947eb88b26bd1aa06cb2749d9"></a>

### `identity`

```cpp
phase_identity atlas::ui::detail::phase_storage< T >::identity
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui/include/atlas/ui/phase_results.hpp#L38)

Immutable once the result is published.

<a name="structatlas_1_1ui_1_1detail_1_1phase__storage_1a4a0a9071ab851a8e82ccc2dd2aaf5add"></a>

### `values`

```cpp
std::pmr::vector<T> atlas::ui::detail::phase_storage< T >::values
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui/include/atlas/ui/phase_results.hpp#L39)

Exclusive slices during execution; const reads after join.

## Public Func

<a name="structatlas_1_1ui_1_1detail_1_1phase__storage_1a530921c6a5626c6a185e409728edda93"></a>

### `phase_storage`

```cpp
atlas::ui::detail::phase_storage< T >::phase_storage(std::shared_ptr< std::pmr::memory_resource > resource, phase_identity id, std::size_t count)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui/include/atlas/ui/phase_results.hpp#L29)

Construct outputs before job admission; destruction retains the resource.

