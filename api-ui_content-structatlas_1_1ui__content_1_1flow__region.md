# atlas::ui_content::flow_region

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/ui_content/include/atlas/ui_content/flow.hpp#L11)

A region owns a history stack and is active while its parent screen is presented.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1flow__region_1aaaadb8b6d95942a3ab08c39f9976a3a7"></a>

### `id`

```cpp
std::string atlas::ui_content::flow_region::id
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/ui_content/include/atlas/ui_content/flow.hpp#L13)

Stable region name.

<a name="structatlas_1_1ui__content_1_1flow__region_1a909db577ed1a141e8eff0ef4399db2bf"></a>

### `initial`

```cpp
std::string atlas::ui_content::flow_region::initial
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/ui_content/include/atlas/ui_content/flow.hpp#L14)

Initial screen in this region.

<a name="structatlas_1_1ui__content_1_1flow__region_1a3b16d07a444bbcafdfc8c38056408fb1"></a>

### `owner`

```cpp
std::string atlas::ui_content::flow_region::owner
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/ui_content/include/atlas/ui_content/flow.hpp#L15)

Parent screen, empty for the single viewport region.

<a name="structatlas_1_1ui__content_1_1flow__region_1add44d27fc7c4e76d29936fb859b0a2a7"></a>

### `host`

```cpp
std::string atlas::ui_content::flow_region::host {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/ui_content/include/atlas/ui_content/flow.hpp#L16)

Stable parent panel hosting this region; empty only for legacy roots.

<a name="structatlas_1_1ui__content_1_1flow__region_1ad5bca990785724f1f1bf800680f30492"></a>

### `remember`

```cpp
bool atlas::ui_content::flow_region::remember = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/ui_content/include/atlas/ui_content/flow.hpp#L17)

Retain lightweight submenu history when its owner is retired.

