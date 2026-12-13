# atlas::localization::context

[Library index](library-localization)

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/localization/include/atlas/localization/context.hpp#L51)

One owner thread selects a language and publishes a validated replacement table.

## Public Func

<a name="classatlas_1_1localization_1_1context_1a1c6e444ce48d84278b2ade34653832b3"></a>

### `context`

```cpp
atlas::localization::context::context(definition source, plural_selector selector=select_plural, diagnostics::services sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/localization/include/atlas/localization/context.hpp#L54)

Validate before publishing revision one.

<a name="classatlas_1_1localization_1_1context_1ab23c84eff1c438b147e100f215134a51"></a>

### `~context`

```cpp
atlas::localization::context::~context()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/localization/include/atlas/localization/context.hpp#L57)

Disable registrations without calling subscribers.

<a name="classatlas_1_1localization_1_1context_1a04643597a60cd2f480b513e72b6b221d"></a>

### `context`

```cpp
atlas::localization::context::context(const context &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/localization/include/atlas/localization/context.hpp#L58)

No process-global mutable locale state.

<a name="classatlas_1_1localization_1_1context_1a697d74fd75a55b63e2b0f4f1adee981d"></a>

### `operator=`

```cpp
context & atlas::localization::context::operator=(const context &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/localization/include/atlas/localization/context.hpp#L59)

Use separate editor and preview contexts.

<a name="classatlas_1_1localization_1_1context_1a8ec113417972e489542141c3d1bbeeef"></a>

### `key`

```cpp
message_key atlas::localization::context::key(std::string_view name) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/localization/include/atlas/localization/context.hpp#L61)

Resolve once; unknown keys fail.

<a name="classatlas_1_1localization_1_1context_1ae2514298cfd902c33f61732df7863405"></a>

### `resolve`

```cpp
resolved_text atlas::localization::context::resolve(message_key key, std::optional< double > count={}) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/localization/include/atlas/localization/context.hpp#L63)

Plurals require an explicit finite count.

<a name="classatlas_1_1localization_1_1context_1a7fe0669a5a28a63828bf972d6c7d42bc"></a>

### `selected_language`

```cpp
std::string atlas::localization::context::selected_language() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/localization/include/atlas/localization/context.hpp#L66)

Requested tag, not fallback provenance.

<a name="classatlas_1_1localization_1_1context_1ab47a9555d26826a4e99d33ed4773340a"></a>

### `revision`

```cpp
std::uint64_t atlas::localization::context::revision() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/localization/include/atlas/localization/context.hpp#L67)

No-op selection does not increment it.

<a name="classatlas_1_1localization_1_1context_1ab3c1fd388c87a57aebd7000109d06e97"></a>

### `select`

```cpp
void atlas::localization::context::select(std::string_view language)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/localization/include/atlas/localization/context.hpp#L68)

Publish on the owner at a caller's frame boundary.

<a name="classatlas_1_1localization_1_1context_1ac49feb6731e07db26ed8170471807e51"></a>

### `reload`

```cpp
void atlas::localization::context::reload(definition source, const std::stop_token &stop={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/localization/include/atlas/localization/context.hpp#L69)

Same key schema; atomic failure.

<a name="classatlas_1_1localization_1_1context_1afb12244f4beb6e6152498f67e2d17fc5"></a>

### `observe`

```cpp
subscription atlas::localization::context::observe(std::function< void(std::uint64_t)> callback)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/localization/include/atlas/localization/context.hpp#L72)

Subscribe to revisions; callbacks may resolve text but cannot mutate this context.

