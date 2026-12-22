# atlas::diagnostics::memory_failure

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/diagnostics/include/atlas/diagnostics/emergency.hpp#L14)

Numeric copy of the primary failure. The caller owns the original error.

## Public Attrib

<a name="structatlas_1_1diagnostics_1_1memory__failure_1a679411bd10d43da6ee31e9c38f43cec6"></a>

### `code`

```cpp
std::uint32_t atlas::diagnostics::memory_failure::code
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/diagnostics/include/atlas/diagnostics/emergency.hpp#L16)

Caller-defined domain code.

<a name="structatlas_1_1diagnostics_1_1memory__failure_1ae63fb558cd057bd7e79992c83b9f1cd0"></a>

### `requested_bytes`

```cpp
std::size_t atlas::diagnostics::memory_failure::requested_bytes
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/diagnostics/include/atlas/diagnostics/emergency.hpp#L17)

Original request size.

<a name="structatlas_1_1diagnostics_1_1memory__failure_1a46c1b33248d8ba81dc76ff35956d7937"></a>

### `alignment`

```cpp
std::size_t atlas::diagnostics::memory_failure::alignment
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/diagnostics/include/atlas/diagnostics/emergency.hpp#L18)

Original requested alignment.

