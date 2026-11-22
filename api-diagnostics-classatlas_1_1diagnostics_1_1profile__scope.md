# atlas::diagnostics::profile_scope

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L139)

RAII duration capture owning its labels and borrowing a profiler that must outlive it.

## Public Func

<a name="classatlas_1_1diagnostics_1_1profile__scope_1a5c804c84aa5066986592cbc1ec096acb"></a>

### `profile_scope`

```cpp
atlas::diagnostics::profile_scope::profile_scope(profiler &capture, std::string_view name, std::string_view category) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L143)

Labels are owned; the profiler must survive this scope.

<a name="classatlas_1_1diagnostics_1_1profile__scope_1ad0900ff5bc6d734cca5f85f151e2eac2"></a>

### `~profile_scope`

```cpp
atlas::diagnostics::profile_scope::~profile_scope()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L145)

Record the elapsed interval only if owned scope-label initialization succeeded.

<a name="classatlas_1_1diagnostics_1_1profile__scope_1af8ce28e3977d0bb2379b9eacffc8150b"></a>

### `profile_scope`

```cpp
atlas::diagnostics::profile_scope::profile_scope(const profile_scope &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L148)

Copy scope labels and capture start time while borrowing a profiler that must outlive the scope.

<a name="classatlas_1_1diagnostics_1_1profile__scope_1abe5caf839bc63784cb96be1681d0c9f0"></a>

### `operator=`

```cpp
profile_scope & atlas::diagnostics::profile_scope::operator=(const profile_scope &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L150)

Disable copy construction/assignment to preserve unique lifecycle ownership.

