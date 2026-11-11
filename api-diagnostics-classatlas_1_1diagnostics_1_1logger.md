# atlas::diagnostics::logger

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L141)

Explicitly owned structured logger with a private optional async backend and bounded admission.

Async admission can drop old messages or reject producers during flush. Inspect statistics; successful write admission is not persistence acknowledgement. Stop callers before destruction.

## Public Func

<a name="classatlas_1_1diagnostics_1_1logger_1a81d8a425e8b44c66dde503bf14c95f79"></a>

### `logger`

```cpp
atlas::diagnostics::logger::logger(logging_options options={}, std::shared_ptr< log_output > output={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L149)

Create an owned logger with explicit limits and an optional injected output.

- **options**: Explicit validated configuration/policy for this instance.

- **output**: Caller-owned output/stream; storage and transport policy belong to its implementation.

<a name="classatlas_1_1diagnostics_1_1logger_1ae0b65267c5086de1336da23ef8e13ddd"></a>

### `~logger`

```cpp
atlas::diagnostics::logger::~logger()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L152)

Drain accepted work and release persistent resources; callers must obey the enclosing coordinator/lifetime contract.

<a name="classatlas_1_1diagnostics_1_1logger_1a8d38b8ea236de168147d590ee0ff1cc7"></a>

### `logger`

```cpp
atlas::diagnostics::logger::logger(const logger &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L154)

Create an owned logger with explicit limits and an optional injected output.

<a name="classatlas_1_1diagnostics_1_1logger_1aec84ea033ac75f5e8c9ab6c0b4af86b2"></a>

### `operator=`

```cpp
logger & atlas::diagnostics::logger::operator=(const logger &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L156)

Disable copy construction/assignment to preserve unique lifecycle ownership.

<a name="classatlas_1_1diagnostics_1_1logger_1a160df7770919f15045d2c395b5087647"></a>

### `enabled`

```cpp
bool atlas::diagnostics::logger::enabled(log_level level, std::string_view category) const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L158)

Configuration-only query; use it before expensive message construction.

<a name="classatlas_1_1diagnostics_1_1logger_1a8017defd92e3675c280084137a1f50f7"></a>

### `write`

```cpp
bool atlas::diagnostics::logger::write(log_level level, std::string_view category, std::string_view message) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L160)

True means submitted to the backend; bounded async overflow can still discard it.

<a name="classatlas_1_1diagnostics_1_1logger_1a7684f1e1c06ed85381baee0754a890f5"></a>

### `flush`

```cpp
bool atlas::diagnostics::logger::flush() noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L162)

Coordinator operations: flush drains prior admitted messages; shutdown also joins.

<a name="classatlas_1_1diagnostics_1_1logger_1ad8d9ee1d99a5ba6e52d49feceffa0494"></a>

### `shutdown`

```cpp
void atlas::diagnostics::logger::shutdown() noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L165)

Stop accepting new roots, drain accepted work and join owned workers; never call from a job.

<a name="classatlas_1_1diagnostics_1_1logger_1abe7d7c98edf1f03af210eb7d82dfeac5"></a>

### `statistics`

```cpp
log_statistics atlas::diagnostics::logger::statistics() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L167)

Return an observational snapshot of this instance's counters without resetting them.

