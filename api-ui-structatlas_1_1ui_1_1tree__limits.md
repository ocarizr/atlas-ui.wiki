# atlas::ui::tree_limits

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/dc3ebe9c7f1161c6782a7b282bb5e1c80e04f6ae/libs/ui/include/atlas/ui/element_tree.hpp#L12)

Fixed live-element capacity and the single producer's per-frame command budgets.

## Public Attrib

<a name="structatlas_1_1ui_1_1tree__limits_1ad0237f0ff408168eff38e22208c5b35b"></a>

### `max_elements`

```cpp
std::uint32_t atlas::ui::tree_limits::max_elements = 4096
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dc3ebe9c7f1161c6782a7b282bb5e1c80e04f6ae/libs/ui/include/atlas/ui/element_tree.hpp#L14)

Supported range is 1..65536; includes every root.

<a name="structatlas_1_1ui_1_1tree__limits_1a6c57a914bb076a481760d09819c14ab6"></a>

### `commands`

```cpp
command_limits atlas::ui::tree_limits::commands {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dc3ebe9c7f1161c6782a7b282bb5e1c80e04f6ae/libs/ui/include/atlas/ui/element_tree.hpp#L15)

Independent raw-write, batch and warning budgets.

