# atlas::diagnostics::log_output

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/c6a838579bc8c324c6244569709a9af35c1ca65a/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L81)

Injected output/storage boundary; implementations own persistence and must not reenter their logger.

Do not reenter the same logger from output methods. Paths, archive names and persistence remain behind the application storage boundary.

## Public Func

<a name="classatlas_1_1diagnostics_1_1log__output_1a30f76173cee742b3ba26d72e729a2dd1"></a>

### `~log_output`

```cpp
virtual atlas::diagnostics::log_output::~log_output()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c6a838579bc8c324c6244569709a9af35c1ca65a/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L85)

Release log output resources and complete its scoped cleanup.

<a name="classatlas_1_1diagnostics_1_1log__output_1adf9eedc8c5b9581781fc434b6b1d7d4b"></a>

### `append`

```cpp
virtual void atlas::diagnostics::log_output::append(std::string_view text)=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c6a838579bc8c324c6244569709a9af35c1ca65a/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L90)

Accept formatted text from the serialized output path; persistence is owned by the implementation.

- **text**: Borrowed formatted text valid only for this call.

<a name="classatlas_1_1diagnostics_1_1log__output_1aa1adf02e9db70285cd8d44c53a0acd6d"></a>

### `record`

```cpp
virtual void atlas::diagnostics::log_output::record(const log_record &entry)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c6a838579bc8c324c6244569709a9af35c1ca65a/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L93)

Borrowed views: copy fields when forwarding records to another thread/editor.

<a name="classatlas_1_1diagnostics_1_1log__output_1af560690120965dfdf1f3f43a56f1def8"></a>

### `flush`

```cpp
virtual void atlas::diagnostics::log_output::flush()=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c6a838579bc8c324c6244569709a9af35c1ca65a/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L100)

Flush implementation-owned output; the logger invokes this on its selected output path.

<a name="classatlas_1_1diagnostics_1_1log__output_1a79a1116759d284d915e052f7fba4960e"></a>

### `supports_rotation`

```cpp
virtual bool atlas::diagnostics::log_output::supports_rotation() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c6a838579bc8c324c6244569709a9af35c1ca65a/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L103)

Report whether the injected output implements storage-owned archive rotation.

<a name="classatlas_1_1diagnostics_1_1log__output_1aedfb4562b6cbaed9ce86e4fd9443a6dd"></a>

### `rotate`

```cpp
virtual void atlas::diagnostics::log_output::rotate(std::size_t retained_files)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c6a838579bc8c324c6244569709a9af35c1ca65a/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L112)

Delegate rotation/retention to the output; the base implementation rejects unsupported rotation.

- **retained_files**: Requested archive retention delegated to storage.

