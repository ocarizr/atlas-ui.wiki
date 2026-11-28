# atlas::ui_text::localized_label

[Library index](library-ui_text)

[Source](https://github.com/ocarizr/atlas-ui/blob/3ff503657db45a632a74d94c4ef3697e2b4a71ed/libs/ui_text/include/atlas/ui_text/localized_label.hpp#L20)

Refresh only on locale/reload/count changes; no per-frame parsing or subscriptions.

## Public Func

<a name="classatlas_1_1ui__text_1_1localized__label_1ab38b6c3d4f50b0495901505a61777a86"></a>

### `localized_label`

```cpp
atlas::ui_text::localized_label::localized_label(localization::context &source, localization::message_key key, text_request font={}, std::optional< double > count={}, diagnostics::services sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3ff503657db45a632a74d94c4ef3697e2b4a71ed/libs/ui_text/include/atlas/ui_text/localized_label.hpp#L23)

Capture font family ownership.

<a name="classatlas_1_1ui__text_1_1localized__label_1aae55212933b324d32dc6fff89b85669d"></a>

### `~localized_label`

```cpp
atlas::ui_text::localized_label::~localized_label()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3ff503657db45a632a74d94c4ef3697e2b4a71ed/libs/ui_text/include/atlas/ui_text/localized_label.hpp#L26)

Disconnect before releasing private label state.

<a name="classatlas_1_1ui__text_1_1localized__label_1a9c2efbfce9212d03a07c3791dcc16d39"></a>

### `localized_label`

```cpp
atlas::ui_text::localized_label::localized_label(const localized_label &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3ff503657db45a632a74d94c4ef3697e2b4a71ed/libs/ui_text/include/atlas/ui_text/localized_label.hpp#L27)

One label owns its change subscription.

<a name="classatlas_1_1ui__text_1_1localized__label_1a0c1e6b36fb5f21bf3ba09f62bfa5fdc9"></a>

### `operator=`

```cpp
localized_label & atlas::ui_text::localized_label::operator=(const localized_label &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3ff503657db45a632a74d94c4ef3697e2b4a71ed/libs/ui_text/include/atlas/ui_text/localized_label.hpp#L28)

No aliased mutable output.

<a name="classatlas_1_1ui__text_1_1localized__label_1af447923cbb8785cdfe2130e963f04a20"></a>

### `snapshot`

```cpp
std::shared_ptr< const localized_layout > atlas::ui_text::localized_label::snapshot() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3ff503657db45a632a74d94c4ef3697e2b4a71ed/libs/ui_text/include/atlas/ui_text/localized_label.hpp#L30)

Retain the last valid shape independently of source and label lifetimes.

<a name="classatlas_1_1ui__text_1_1localized__label_1a0782e56f6b23ddf6e9ac08a8886bfa60"></a>

### `set_count`

```cpp
void atlas::ui_text::localized_label::set_count(localization::context &source, std::optional< double > count)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3ff503657db45a632a74d94c4ef3697e2b4a71ed/libs/ui_text/include/atlas/ui_text/localized_label.hpp#L32)

Shape a candidate count using an explicitly live source context.

<a name="classatlas_1_1ui__text_1_1localized__label_1a5578dd54fb204029ee9258ac7778cf46"></a>

### `refresh`

```cpp
void atlas::ui_text::localized_label::refresh(localization::context &source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3ff503657db45a632a74d94c4ef3697e2b4a71ed/libs/ui_text/include/atlas/ui_text/localized_label.hpp#L33)

Retry a failed automatic shape refresh.

<a name="classatlas_1_1ui__text_1_1localized__label_1aedf7715ec4165879da8f1d2b990f95b5"></a>

### `apply_metrics`

```cpp
void atlas::ui_text::localized_label::apply_metrics(ui::element_tree &tree, ui::element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3ff503657db45a632a74d94c4ef3697e2b4a71ed/libs/ui_text/include/atlas/ui_text/localized_label.hpp#L35)

Publish natural dimensions through normal owner-side layout invalidation.

