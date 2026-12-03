# atlas::jobs::access_guard

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L127)

Declare every access before touching the memory. The guard belongs to this callback's scope; it neither owns the memory nor performs the user's accesses.

## Public Func

<a name="classatlas_1_1jobs_1_1access__guard_1a971fcb400dd8e58ff8efa09304921500"></a>

### `access_guard`

```cpp
atlas::jobs::access_guard::access_guard()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L132)

Initialize move-only declared-access registration; destroy it inside the callback before the last access ends.

<a name="classatlas_1_1jobs_1_1access__guard_1acfdeb993f719313e7e28280a28adce12"></a>

### `~access_guard`

```cpp
atlas::jobs::access_guard::~access_guard()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L134)

Retire this live access registration without throwing.

<a name="classatlas_1_1jobs_1_1access__guard_1a916aa8472fa98b50493c6e87bba3c2d9"></a>

### `access_guard`

```cpp
atlas::jobs::access_guard::access_guard(access_guard &&other) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L137)

Initialize move-only declared-access registration; destroy it inside the callback before the last access ends.

<a name="classatlas_1_1jobs_1_1access__guard_1a7d43baa1303088d37624041da0d29db3"></a>

### `operator=`

```cpp
access_guard & atlas::jobs::access_guard::operator=(access_guard &&other) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L139)

Transfer the owned state and leave the moved-from object safely destructible.

<a name="classatlas_1_1jobs_1_1access__guard_1a51f8833c6e9b6c38a20ce760334b7db1"></a>

### `access_guard`

```cpp
atlas::jobs::access_guard::access_guard(const access_guard &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L141)

Disable copy construction/assignment to preserve unique lifecycle ownership.

<a name="classatlas_1_1jobs_1_1access__guard_1ad96f826063fd8fa5d95bfd8e6715fe59"></a>

### `operator=`

```cpp
access_guard & atlas::jobs::access_guard::operator=(const access_guard &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L143)

Disable copy construction/assignment to preserve unique lifecycle ownership.

