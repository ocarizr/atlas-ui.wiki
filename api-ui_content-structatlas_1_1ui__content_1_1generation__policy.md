# atlas::ui_content::generation_policy

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L47)

Geometric sizing remains the host panel's responsibility.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1generation__policy_1a8bca8c2c220121d664dcfe0f17863651"></a>

### `capacity`

```cpp
generation_capacity atlas::ui_content::generation_policy::capacity = generation_capacity::dynamic
```

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L49)

Source-sized by default.

<a name="structatlas_1_1ui__content_1_1generation__policy_1acb0756eb144b0e2684a0538f21e2dd5d"></a>

### `count`

```cpp
std::size_t atlas::ui_content::generation_policy::count = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L50)

Required fixed count; zero is valid.

<a name="structatlas_1_1ui__content_1_1generation__policy_1a987b110b9f73a4dbe973a9351b3907da"></a>

### `empty`

```cpp
empty_cell_policy atlas::ui_content::generation_policy::empty = empty_cell_policy::available
```

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L51)

Absent record policy.

<a name="structatlas_1_1ui__content_1_1generation__policy_1a3b59b52089a650a1e28fe9fcbd0bb3f4"></a>

### `virtualization`

```cpp
std::optional<generation_virtualization> atlas::ui_content::generation_policy::virtualization {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L52)

Opt into vertical scroll cells.

