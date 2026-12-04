# atlas::ui::palette_context

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/35c22af791deeecabbae8235bf41ecdaac97e0fe/libs/ui/include/atlas/ui/palette.hpp#L55)

Explicit noncopyable owner-affine selection; no mutable global theme state.

## Public Func

<a name="classatlas_1_1ui_1_1palette__context_1a55575964301d5cde4292c7d0df24660b"></a>

### `palette_context`

```cpp
atlas::ui::palette_context::palette_context(std::shared_ptr< const palette > initial, diagnostics::services sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/35c22af791deeecabbae8235bf41ecdaac97e0fe/libs/ui/include/atlas/ui/palette.hpp#L58)

Require a complete palette.

<a name="classatlas_1_1ui_1_1palette__context_1ab251f33af621aaba77df9259fe2b558b"></a>

### `palette_context`

```cpp
atlas::ui::palette_context::palette_context(const palette_context &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/35c22af791deeecabbae8235bf41ecdaac97e0fe/libs/ui/include/atlas/ui/palette.hpp#L60)

Context identity belongs to its host.

<a name="classatlas_1_1ui_1_1palette__context_1a0e2cfd21da36851233ecb53c8998a92b"></a>

### `operator=`

```cpp
palette_context & atlas::ui::palette_context::operator=(const palette_context &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/35c22af791deeecabbae8235bf41ecdaac97e0fe/libs/ui/include/atlas/ui/palette.hpp#L61)

No shared mutable copies.

<a name="classatlas_1_1ui_1_1palette__context_1ad5bb6df41188c7de96fbe7fa48ec2e14"></a>

### `select`

```cpp
void atlas::ui::palette_context::select(std::shared_ptr< const palette > candidate)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/35c22af791deeecabbae8235bf41ecdaac97e0fe/libs/ui/include/atlas/ui/palette.hpp#L62)

Commit compatible snapshot only.

<a name="classatlas_1_1ui_1_1palette__context_1a49aa12ef459bb7f4d7a612084338b8ea"></a>

### `snapshot`

```cpp
std::shared_ptr< const palette > atlas::ui::palette_context::snapshot() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/35c22af791deeecabbae8235bf41ecdaac97e0fe/libs/ui/include/atlas/ui/palette.hpp#L63)

Capture on the owner.

<a name="classatlas_1_1ui_1_1palette__context_1a64711d4a59a66cefb6f0aab7738c7714"></a>

### `revision`

```cpp
std::uint64_t atlas::ui::palette_context::revision() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/35c22af791deeecabbae8235bf41ecdaac97e0fe/libs/ui/include/atlas/ui/palette.hpp#L64)

One-based; no-op reselection is unchanged.

