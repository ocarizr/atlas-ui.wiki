# atlas::ui_content::focus_navigation

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui_content/include/atlas/ui_content/document.hpp#L99)

Document-local focus destinations without transient runtime identities.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1focus__navigation_1a7ab94cb6847eafd360eea9d86a827b2f"></a>

### `destinations`

```cpp
std::array<std::string, 6> atlas::ui_content::focus_navigation::destinations {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui_content/include/atlas/ui_content/document.hpp#L101)

Direction-indexed stable element IDs.

<a name="structatlas_1_1ui__content_1_1focus__navigation_1a83c413e6bdab7b40c062f00d9b86d36f"></a>

### `blocked`

```cpp
std::array<bool, 6> atlas::ui_content::focus_navigation::blocked {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui_content/include/atlas/ui_content/document.hpp#L102)

Explicitly disabled directions.

<a name="structatlas_1_1ui__content_1_1focus__navigation_1abc399e05b5b0b2638ed2f1ef082303d6"></a>

### `tab_order`

```cpp
std::int32_t atlas::ui_content::focus_navigation::tab_order = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui_content/include/atlas/ui_content/document.hpp#L103)

Ordered focus priority.

<a name="structatlas_1_1ui__content_1_1focus__navigation_1a97e352eb3d395408b283b7cd3e8705ef"></a>

### `tab_stop`

```cpp
bool atlas::ui_content::focus_navigation::tab_stop = true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui_content/include/atlas/ui_content/document.hpp#L104)

Ordered traversal participation.

