# atlas::ui_content::flow_presentation

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui_content/include/atlas/ui_content/flow.hpp#L145)

Ordered back to front, including child regions.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1flow__presentation_1aa8dc43dd329c485f6c3405e6b15070e1"></a>

### `region`

```cpp
std::string_view atlas::ui_content::flow_presentation::region
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui_content/include/atlas/ui_content/flow.hpp#L147)

Borrowed region name.

<a name="structatlas_1_1ui__content_1_1flow__presentation_1a9ebbf1db108921927b466b055c051ae4"></a>

### `screen`

```cpp
std::string_view atlas::ui_content::flow_presentation::screen
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui_content/include/atlas/ui_content/flow.hpp#L148)

Borrowed screen name.

<a name="structatlas_1_1ui__content_1_1flow__presentation_1aae687ac156f0c1ddf4d7baa77555fcec"></a>

### `view`

```cpp
instance* atlas::ui_content::flow_presentation::view
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui_content/include/atlas/ui_content/flow.hpp#L149)

Borrowed live composition until the next publication.

<a name="structatlas_1_1ui__content_1_1flow__presentation_1af1e92edb51cc3f72943b6176eb01886a"></a>

### `input`

```cpp
bool atlas::ui_content::flow_presentation::input
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui_content/include/atlas/ui_content/flow.hpp#L150)

Host should dispatch input only to foreground compositions.

<a name="structatlas_1_1ui__content_1_1flow__presentation_1ae2b2eca984caf1860d78f86f7d556f68"></a>

### `host`

```cpp
std::string_view atlas::ui_content::flow_presentation::host {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui_content/include/atlas/ui_content/flow.hpp#L151)

Stable submenu host ID in the parent composition.

<a name="structatlas_1_1ui__content_1_1flow__presentation_1a878c48b4751670f67d0f3d7fe5ea894e"></a>

### `parent`

```cpp
instance* atlas::ui_content::flow_presentation::parent = nullptr
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui_content/include/atlas/ui_content/flow.hpp#L152)

Borrowed parent composition for host layout/clip integration.

<a name="structatlas_1_1ui__content_1_1flow__presentation_1a4db6326295526e2f56b14ea36486b1b8"></a>

### `popup`

```cpp
std::optional<popup_policy> atlas::ui_content::flow_presentation::popup {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui_content/include/atlas/ui_content/flow.hpp#L153)

Effective popup policy, absent for regular screens.

