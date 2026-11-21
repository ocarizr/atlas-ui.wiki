# atlas::ui_content::popup_policy

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/dc3ebe9c7f1161c6782a7b282bb5e1c80e04f6ae/libs/ui_content/include/atlas/ui_content/document.hpp#L96)

Popup defaults shared by source assets and optional Flow-instance overrides.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1popup__policy_1a550d14f0f45425a03d165c9f61a1a757"></a>

### `modal`

```cpp
bool atlas::ui_content::popup_policy::modal = true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dc3ebe9c7f1161c6782a7b282bb5e1c80e04f6ae/libs/ui_content/include/atlas/ui_content/document.hpp#L98)

Suspend lower input; modeless pointer routing belongs to the host.

<a name="structatlas_1_1ui__content_1_1popup__policy_1a22f6b665a65f4ac011a255f4de779ecd"></a>

### `dismiss_outside`

```cpp
bool atlas::ui_content::popup_policy::dismiss_outside = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dc3ebe9c7f1161c6782a7b282bb5e1c80e04f6ae/libs/ui_content/include/atlas/ui_content/document.hpp#L99)

Outside dismissal must consume the gesture.

<a name="structatlas_1_1ui__content_1_1popup__policy_1a9b9dbfbf756f70716acac011cda85fad"></a>

### `dismiss_back`

```cpp
bool atlas::ui_content::popup_policy::dismiss_back = true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dc3ebe9c7f1161c6782a7b282bb5e1c80e04f6ae/libs/ui_content/include/atlas/ui_content/document.hpp#L100)

Permit the semantic Back action to close this popup.

## Public Func

<a name="structatlas_1_1ui__content_1_1popup__policy_1a2160b7e7d5e5b05ea53329b12d8a2217"></a>

### `operator==`

```cpp
bool atlas::ui_content::popup_policy::operator==(const popup_policy &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dc3ebe9c7f1161c6782a7b282bb5e1c80e04f6ae/libs/ui_content/include/atlas/ui_content/document.hpp#L101)

Exact policy equality.

