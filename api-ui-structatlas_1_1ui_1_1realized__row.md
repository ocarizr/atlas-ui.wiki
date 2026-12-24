# atlas::ui::realized_row

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/ui/include/atlas/ui/virtual_list.hpp#L24)

Immutable realized range observation; valid only until the next successful update.

## Public Attrib

<a name="structatlas_1_1ui_1_1realized__row_1ab6baf13b2bdb2e02838eeaf66fb0bdaa"></a>

### `index`

```cpp
std::size_t atlas::ui::realized_row::index = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/ui/include/atlas/ui/virtual_list.hpp#L26)

Current logical order, independent of slot order.

<a name="structatlas_1_1ui_1_1realized__row_1a47c015842f07770a73eeda76d3e2cb22"></a>

### `item`

```cpp
logical_item atlas::ui::realized_row::item {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/ui/include/atlas/ui/virtual_list.hpp#L27)

Exact source geometry and binding revision.

<a name="structatlas_1_1ui_1_1realized__row_1ad60c8ad630c66a1ada6d275ac0c0ebe2"></a>

### `ticket`

```cpp
row_ticket atlas::ui::realized_row::ticket {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/ui/include/atlas/ui/virtual_list.hpp#L28)

Current logical-to-physical association.

