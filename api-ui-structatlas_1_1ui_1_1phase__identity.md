# atlas::ui::phase_identity

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui/include/atlas/ui/phase_results.hpp#L17)

Owner-thread coordinator publishing joined results.

Explicit publication identity; zero denotes an empty or moved-from result.

## Public Attrib

<a name="structatlas_1_1ui_1_1phase__identity_1a2a0eeb31d7b104a67b327361e51561cb"></a>

### `frame`

```cpp
std::uint64_t atlas::ui::phase_identity::frame = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui/include/atlas/ui/phase_results.hpp#L19)

Application-chosen increasing frame identity.

<a name="structatlas_1_1ui_1_1phase__identity_1ad8adefe705c944adcdaf4adfb706f9c4"></a>

### `ordinal`

```cpp
std::uint32_t atlas::ui::phase_identity::ordinal = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui/include/atlas/ui/phase_results.hpp#L20)

One-based attempted phase within that frame.

## Public Func

<a name="structatlas_1_1ui_1_1phase__identity_1a1c89b520313a5661ae930b0202d3f983"></a>

### `operator==`

```cpp
bool atlas::ui::phase_identity::operator==(const phase_identity &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui/include/atlas/ui/phase_results.hpp#L21)

Compare the complete identity.

