# atlas::ui_text::uploaded_atlas

[Library index](library-ui_text)

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui_text/include/atlas/ui_text/paint.hpp#L26)

GPU-coordinator owner of one immutable atlas version.

## Public Func

<a name="classatlas_1_1ui__text_1_1uploaded__atlas_1a842ca19b8ada0e4d7061e70930a7ee53"></a>

### `uploaded_atlas`

```cpp
atlas::ui_text::uploaded_atlas::uploaded_atlas(renderer::resource_store &resources, const glyph_atlas &atlas, std::uint64_t first_texture_key, const diagnostics::services &sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui_text/include/atlas/ui_text/paint.hpp#L30)

Admit page uploads without waiting; roll back handles if admission fails.

<a name="classatlas_1_1ui__text_1_1uploaded__atlas_1af64514359a4e5f151e34b607c222023e"></a>

### `~uploaded_atlas`

```cpp
atlas::ui_text::uploaded_atlas::~uploaded_atlas()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui_text/include/atlas/ui_text/paint.hpp#L32)

Release handles on the graphics owner; store retains in-flight uses.

<a name="classatlas_1_1ui__text_1_1uploaded__atlas_1a4ee0599199defe1e8c8baef8a8a45c15"></a>

### `uploaded_atlas`

```cpp
atlas::ui_text::uploaded_atlas::uploaded_atlas(const uploaded_atlas &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui_text/include/atlas/ui_text/paint.hpp#L33)

Unique atlas handle ownership.

<a name="classatlas_1_1ui__text_1_1uploaded__atlas_1a2dc4985c7fb453323caf72e300a86d7a"></a>

### `operator=`

```cpp
uploaded_atlas & atlas::ui_text::uploaded_atlas::operator=(const uploaded_atlas &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui_text/include/atlas/ui_text/paint.hpp#L35)

No shared release responsibility.

<a name="classatlas_1_1ui__text_1_1uploaded__atlas_1abd58b8b12619f3640e87ea422a7df0e2"></a>

### `ready`

```cpp
bool atlas::ui_text::uploaded_atlas::ready() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui_text/include/atlas/ui_text/paint.hpp#L36)

Poll the atlas's initialization without waiting.

<a name="classatlas_1_1ui__text_1_1uploaded__atlas_1adcba1f069b8da2b05f3d0bd69f3b5044"></a>

### `bindings`

```cpp
std::span< const ui_renderer::texture_binding > atlas::ui_text::uploaded_atlas::bindings() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui_text/include/atlas/ui_text/paint.hpp#L37)

Borrow SRVs.

