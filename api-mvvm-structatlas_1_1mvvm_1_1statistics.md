# atlas::mvvm::statistics

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/310f09f6c0123609eb45395db8af72ad50ff838e/libs/mvvm/include/atlas/mvvm/view_model.hpp#L72)

Last frame counters; equality suppression is distinct from explicit signal delivery.

## Public Attrib

<a name="structatlas_1_1mvvm_1_1statistics_1a6e1caf87725f39c1a760fd9b0c144d3d"></a>

### `frame`

```cpp
std::uint64_t atlas::mvvm::statistics::frame = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/310f09f6c0123609eb45395db8af72ad50ff838e/libs/mvvm/include/atlas/mvvm/view_model.hpp#L74)

Last admitted frame.

<a name="structatlas_1_1mvvm_1_1statistics_1a109e4c3eb34279c572c82936ec4c962d"></a>

### `commands`

```cpp
std::size_t atlas::mvvm::statistics::commands = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/310f09f6c0123609eb45395db8af72ad50ff838e/libs/mvvm/include/atlas/mvvm/view_model.hpp#L75)

Includes writes that coalesced or produced no change.

<a name="structatlas_1_1mvvm_1_1statistics_1ab1fdc252ba4f9fd8cd74262c98134aab"></a>

### `callbacks`

```cpp
std::size_t atlas::mvvm::statistics::callbacks = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/310f09f6c0123609eb45395db8af72ad50ff838e/libs/mvvm/include/atlas/mvvm/view_model.hpp#L76)

Attempts, including a failing observer.

<a name="structatlas_1_1mvvm_1_1statistics_1a0907534e8a0975373accbfb7be433b47"></a>

### `conflicts`

```cpp
std::size_t atlas::mvvm::statistics::conflicts = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/310f09f6c0123609eb45395db8af72ad50ff838e/libs/mvvm/include/atlas/mvvm/view_model.hpp#L77)

Different pending values coalesced for one field.

<a name="structatlas_1_1mvvm_1_1statistics_1acbacca71072314eaba6331a601c5a66b"></a>

### `failed`

```cpp
bool atlas::mvvm::statistics::failed = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/310f09f6c0123609eb45395db8af72ad50ff838e/libs/mvvm/include/atlas/mvvm/view_model.hpp#L78)

Explicit reset required after an admitted flush failure.

