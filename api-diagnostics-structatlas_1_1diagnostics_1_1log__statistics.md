# atlas::diagnostics::log_statistics

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L116)

Observational logging admission, filtering, output, loss and failure counts.

## Public Attrib

<a name="structatlas_1_1diagnostics_1_1log__statistics_1a2486d776c49233178a5a1cc457637429"></a>

### `submitted`

```cpp
std::uint64_t atlas::diagnostics::log_statistics::submitted {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L120)

Messages admitted to the logger backend, including messages later lost to async overflow.

<a name="structatlas_1_1diagnostics_1_1log__statistics_1a2027f36753e5e1d80404c147ef5a612a"></a>

### `filtered`

```cpp
std::uint64_t atlas::diagnostics::log_statistics::filtered {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L122)

Messages rejected by immutable severity/category configuration.

<a name="structatlas_1_1diagnostics_1_1log__statistics_1a512bbb1e4522a899365909a71815aa31"></a>

### `written`

```cpp
std::uint64_t atlas::diagnostics::log_statistics::written {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L124)

Records successfully accepted by the injected output.

<a name="structatlas_1_1diagnostics_1_1log__statistics_1abecb3dc30309e6723b31865837867c77"></a>

### `dropped`

```cpp
std::uint64_t atlas::diagnostics::log_statistics::dropped {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L126)

Messages lost to bounded async overflow or rejected during administrative flush.

<a name="structatlas_1_1diagnostics_1_1log__statistics_1a895e1c0295a63d6cf694cf56895e44f0"></a>

### `errors`

```cpp
std::uint64_t atlas::diagnostics::log_statistics::errors {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L128)

Contained validation, formatting and output failures.

