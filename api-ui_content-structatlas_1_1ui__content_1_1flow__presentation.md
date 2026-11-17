# atlas::ui_content::flow_presentation

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/98bb2841e4f7696a323287ebc03eb541bed7dfc0/libs/ui_content/include/atlas/ui_content/flow.hpp#L122)

Ordered back to front, including child regions.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1flow__presentation_1aa8dc43dd329c485f6c3405e6b15070e1"></a>

### `region`

```cpp
std::string_view atlas::ui_content::flow_presentation::region
```

[Source](https://github.com/ocarizr/atlas-ui/blob/98bb2841e4f7696a323287ebc03eb541bed7dfc0/libs/ui_content/include/atlas/ui_content/flow.hpp#L124)

Borrowed region name.

<a name="structatlas_1_1ui__content_1_1flow__presentation_1a9ebbf1db108921927b466b055c051ae4"></a>

### `screen`

```cpp
std::string_view atlas::ui_content::flow_presentation::screen
```

[Source](https://github.com/ocarizr/atlas-ui/blob/98bb2841e4f7696a323287ebc03eb541bed7dfc0/libs/ui_content/include/atlas/ui_content/flow.hpp#L125)

Borrowed screen name.

<a name="structatlas_1_1ui__content_1_1flow__presentation_1aae687ac156f0c1ddf4d7baa77555fcec"></a>

### `view`

```cpp
instance* atlas::ui_content::flow_presentation::view
```

[Source](https://github.com/ocarizr/atlas-ui/blob/98bb2841e4f7696a323287ebc03eb541bed7dfc0/libs/ui_content/include/atlas/ui_content/flow.hpp#L126)

Borrowed live composition until the next publication.

<a name="structatlas_1_1ui__content_1_1flow__presentation_1af1e92edb51cc3f72943b6176eb01886a"></a>

### `input`

```cpp
bool atlas::ui_content::flow_presentation::input
```

[Source](https://github.com/ocarizr/atlas-ui/blob/98bb2841e4f7696a323287ebc03eb541bed7dfc0/libs/ui_content/include/atlas/ui_content/flow.hpp#L127)

Host should dispatch input only to foreground compositions.

