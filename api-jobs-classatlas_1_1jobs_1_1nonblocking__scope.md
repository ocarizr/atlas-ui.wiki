# atlas::jobs::nonblocking_scope

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/execution.hpp#L14)

Mark an inline notification as unable to wait, pump or drain work.

Nest on the calling thread. Destroy on that same thread before returning.

## Public Func

<a name="classatlas_1_1jobs_1_1nonblocking__scope_1a7176013262ecbd8ffe46738d3aaae3aa"></a>

### `nonblocking_scope`

```cpp
atlas::jobs::nonblocking_scope::nonblocking_scope() noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/execution.hpp#L17)

Save the enclosing thread restriction.

<a name="classatlas_1_1jobs_1_1nonblocking__scope_1a9173bd03b00726cb97dc53d203284f5e"></a>

### `~nonblocking_scope`

```cpp
atlas::jobs::nonblocking_scope::~nonblocking_scope()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/execution.hpp#L18)

Restore it even when a callback exits early.

<a name="classatlas_1_1jobs_1_1nonblocking__scope_1a22525af5d5ad07fa1e13a44ffde71b93"></a>

### `nonblocking_scope`

```cpp
atlas::jobs::nonblocking_scope::nonblocking_scope(const nonblocking_scope &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/execution.hpp#L19)

Thread-local ownership.

<a name="classatlas_1_1jobs_1_1nonblocking__scope_1a95e22515973668997265c9dc038c2555"></a>

### `operator=`

```cpp
nonblocking_scope & atlas::jobs::nonblocking_scope::operator=(const nonblocking_scope &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/execution.hpp#L20)

No transfer.

