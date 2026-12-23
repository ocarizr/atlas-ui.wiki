# atlas::application::project_descriptor

[Library index](library-application)

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/application/include/atlas/application/project_descriptor.hpp#L14)

An immutable validated layout. Catalog keys are independent of directory names.

## Public Type

<a name="classatlas_1_1application_1_1project__descriptor_1a9ab6391aae2e63afd06e4a72d3915094"></a>

### `directories`

```cpp
using atlas::application::project_descriptor::directories = std::map<std::string, std::filesystem::path, std::less<>>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/application/include/atlas/application/project_descriptor.hpp#L18)

Absolute directories keyed by their schema or catalog names.

## Public Func

<a name="classatlas_1_1application_1_1project__descriptor_1a4275e49bfd2de7178b45319d47f73fc5"></a>

### `project_descriptor`

```cpp
atlas::application::project_descriptor::project_descriptor()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/application/include/atlas/application/project_descriptor.hpp#L20)

Start with an empty layout.

<a name="classatlas_1_1application_1_1project__descriptor_1a5ad75315598f51b380709e875242c0cd"></a>

### `project_descriptor`

```cpp
atlas::application::project_descriptor::project_descriptor(const project_descriptor &)=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/application/include/atlas/application/project_descriptor.hpp#L21)

Copy the resolved directories.

<a name="classatlas_1_1application_1_1project__descriptor_1a2a2aa8f5bda336e94a1d3d139b41ed89"></a>

### `project_descriptor`

```cpp
atlas::application::project_descriptor::project_descriptor(project_descriptor &&) =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/application/include/atlas/application/project_descriptor.hpp#L23)

Moving the directory maps can allocate on Windows.

<a name="classatlas_1_1application_1_1project__descriptor_1a5bb920b749761f1d9f4b5a9013f2ae38"></a>

### `operator=`

```cpp
project_descriptor & atlas::application::project_descriptor::operator=(const project_descriptor &)=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/application/include/atlas/application/project_descriptor.hpp#L24)

Copy the layout.

<a name="classatlas_1_1application_1_1project__descriptor_1aa02e16f78219c56df4e08cd89010cf18"></a>

### `operator=`

```cpp
project_descriptor & atlas::application::project_descriptor::operator=(project_descriptor &&)=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/application/include/atlas/application/project_descriptor.hpp#L25)

Transfer the layout.

<a name="classatlas_1_1application_1_1project__descriptor_1ab7c280bb314f332fee7fe56132de340f"></a>

### `root`

```cpp
const std::filesystem::path & atlas::application::project_descriptor::root() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/application/include/atlas/application/project_descriptor.hpp#L28)

Return the canonical directory that contains the descriptor.

<a name="classatlas_1_1application_1_1project__descriptor_1a33e7e1001f60d8c96d724226f301c421"></a>

### `catalog`

```cpp
std::filesystem::path atlas::application::project_descriptor::catalog() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/application/include/atlas/application/project_descriptor.hpp#L34)

Resolve the project-owned catalog path.

<a name="classatlas_1_1application_1_1project__descriptor_1ac139539cfc146b5b16584e695b4761c1"></a>

### `source_roots`

```cpp
const directories & atlas::application::project_descriptor::source_roots() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/application/include/atlas/application/project_descriptor.hpp#L37)

Return the complete typed source map used to bind a catalog.

<a name="classatlas_1_1application_1_1project__descriptor_1ad3feee173f6b48fbf4108a4b8c78282a"></a>

### `source_root`

```cpp
const std::filesystem::path & atlas::application::project_descriptor::source_root(std::string_view key) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/application/include/atlas/application/project_descriptor.hpp#L43)

Find the directory for a stable catalog root key.

<a name="classatlas_1_1application_1_1project__descriptor_1aa4d191e3915105e625d911075107d938"></a>

### `area`

```cpp
const std::filesystem::path & atlas::application::project_descriptor::area(std::string_view key) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/application/include/atlas/application/project_descriptor.hpp#L45)

Find a project-owned directory by its schema key.

