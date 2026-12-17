# atlas::ui::focus_navigation_scope

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/a701da20aeffc671d5b15cf53049422e4ac4286c/libs/ui/include/atlas/ui/focus_navigation.hpp#L46)

Automatic traversal stays inside its nearest configured scope or independent root.

## Public Attrib

<a name="structatlas_1_1ui_1_1focus__navigation__scope_1ad61cf4c5367e9d6a6960f8b8b74255e2"></a>

### `actions`

```cpp
focus_navigation_actions atlas::ui::focus_navigation_scope::actions {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a701da20aeffc671d5b15cf53049422e4ac4286c/libs/ui/include/atlas/ui/focus_navigation.hpp#L48)

Can target this group from elsewhere in the view.

<a name="structatlas_1_1ui_1_1focus__navigation__scope_1a43cfac26e0275707205da70895a88537"></a>

### `wrap_horizontal`

```cpp
bool atlas::ui::focus_navigation_scope::wrap_horizontal =
false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a701da20aeffc671d5b15cf53049422e4ac4286c/libs/ui/include/atlas/ui/focus_navigation.hpp#L49)

Search the opposite horizontal edge when no forward item exists.

<a name="structatlas_1_1ui_1_1focus__navigation__scope_1a8719c8bc411763439a49b230570ad6f1"></a>

### `wrap_vertical`

```cpp
bool atlas::ui::focus_navigation_scope::wrap_vertical = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a701da20aeffc671d5b15cf53049422e4ac4286c/libs/ui/include/atlas/ui/focus_navigation.hpp#L51)

Search the opposite vertical edge.

<a name="structatlas_1_1ui_1_1focus__navigation__scope_1a9378ffcb2ab0daf017860d6b6aac69d9"></a>

### `wrap_tab`

```cpp
bool atlas::ui::focus_navigation_scope::wrap_tab = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a701da20aeffc671d5b15cf53049422e4ac4286c/libs/ui/include/atlas/ui/focus_navigation.hpp#L52)

Cycle ordered traversal at an endpoint.

