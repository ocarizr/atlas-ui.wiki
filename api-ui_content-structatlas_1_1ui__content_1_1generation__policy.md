# atlas::ui_content::generation_policy

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L27)

Geometric sizing remains the host panel's responsibility.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1generation__policy_1a8bca8c2c220121d664dcfe0f17863651"></a>

### `capacity`

```cpp
generation_capacity atlas::ui_content::generation_policy::capacity = generation_capacity::dynamic
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L29)

Source-sized by default.

<a name="structatlas_1_1ui__content_1_1generation__policy_1acb0756eb144b0e2684a0538f21e2dd5d"></a>

### `count`

```cpp
std::size_t atlas::ui_content::generation_policy::count = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L30)

Required fixed count; zero is valid.

<a name="structatlas_1_1ui__content_1_1generation__policy_1a987b110b9f73a4dbe973a9351b3907da"></a>

### `empty`

```cpp
empty_cell_policy atlas::ui_content::generation_policy::empty = empty_cell_policy::available
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L31)

Absent record policy.

