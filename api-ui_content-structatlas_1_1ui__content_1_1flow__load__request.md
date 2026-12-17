# atlas::ui_content::flow_load_request

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/ui_content/include/atlas/ui_content/flow.hpp#L112)

A load owns its request until it returns a privately composed instance.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1flow__load__request_1ac4ade65f47235138c89cfe9f414d3fc4"></a>

### `source`

```cpp
assets::asset_ref atlas::ui_content::flow_load_request::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/ui_content/include/atlas/ui_content/flow.hpp#L114)

Typed UI asset to prepare.

<a name="structatlas_1_1ui__content_1_1flow__load__request_1a07015493faec4695bca518efd9a7d968"></a>

### `controls`

```cpp
std::vector<flow_control> atlas::ui_content::flow_load_request::controls
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/ui_content/include/atlas/ui_content/flow.hpp#L115)

Authored routes for this screen only.

<a name="structatlas_1_1ui__content_1_1flow__load__request_1a03f0cb48c65cab0edf68a057393b4a90"></a>

### `dispatch`

```cpp
flow_dispatch atlas::ui_content::flow_load_request::dispatch
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/ui_content/include/atlas/ui_content/flow.hpp#L116)

Routes attached to this exact candidate generation.

<a name="structatlas_1_1ui__content_1_1flow__load__request_1a7f044072b00a84212d5f43e77f9c5273"></a>

### `screen`

```cpp
std::string atlas::ui_content::flow_load_request::screen {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/ui_content/include/atlas/ui_content/flow.hpp#L117)

Exact graph instance, including repeated use of the same asset.

<a name="structatlas_1_1ui__content_1_1flow__load__request_1ad2a9aa68f8b315769643ed743dc48fa7"></a>

### `dispatch_event`

```cpp
std::function<void(const event_action&)> atlas::ui_content::flow_load_request::dispatch_event {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/ui_content/include/atlas/ui_content/flow.hpp#L118)

Exact owning instance bridge.

