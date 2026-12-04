# atlas::diagnostics::log_record

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L60)

Call-scoped structured message views; copy fields before asynchronous forwarding.

## Public Attrib

<a name="structatlas_1_1diagnostics_1_1log__record_1af0a1c04f195b271ce3ea4ef2190dc959"></a>

### `level`

```cpp
log_level atlas::diagnostics::log_record::level
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L63)

Severity of the structured record being delivered.

<a name="structatlas_1_1diagnostics_1_1log__record_1a0c5b16f46ba0825d06636c9fefb9e11f"></a>

### `category`

```cpp
std::string_view atlas::diagnostics::log_record::category
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L65)

Borrowed category; copy before retaining asynchronously.

<a name="structatlas_1_1diagnostics_1_1log__record_1a602df5ef319083a11803ef8700352375"></a>

### `message`

```cpp
std::string_view atlas::diagnostics::log_record::message
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L67)

Borrowed message; copy before retaining asynchronously.

<a name="structatlas_1_1diagnostics_1_1log__record_1a10dee074f6a7027f625a58191796d9e9"></a>

### `formatted`

```cpp
std::string_view atlas::diagnostics::log_record::formatted
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L69)

Borrowed formatted text; copy before retaining asynchronously.

<a name="structatlas_1_1diagnostics_1_1log__record_1ad66b58937cefd1d587641e6347396f95"></a>

### `timestamp`

```cpp
std::chrono::system_clock::time_point atlas::diagnostics::log_record::timestamp
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L71)

Producer wall-clock timestamp supplied with this record.

<a name="structatlas_1_1diagnostics_1_1log__record_1a60dc533aeafb2129f0567be30a2d170d"></a>

### `thread_id`

```cpp
std::uint64_t atlas::diagnostics::log_record::thread_id
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L73)

Original producer thread identity, independent of the output backend's thread.

