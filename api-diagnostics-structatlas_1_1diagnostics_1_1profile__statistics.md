# atlas::diagnostics::profile_statistics

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L35)

Recorded/dropped/error counts and retained event payload bytes for bounded capture.

## Public Attrib

<a name="structatlas_1_1diagnostics_1_1profile__statistics_1acf13a57a7fcc7a9908038410fba2a4d0"></a>

### `recorded`

```cpp
std::size_t atlas::diagnostics::profile_statistics::recorded {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L38)

Events successfully retained by the bounded profiling capture.

<a name="structatlas_1_1diagnostics_1_1profile__statistics_1abac595f88e3e51995b3e85d4b847b373"></a>

### `dropped`

```cpp
std::size_t atlas::diagnostics::profile_statistics::dropped {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L40)

Events rejected by event-count or retained-string capacity.

<a name="structatlas_1_1diagnostics_1_1profile__statistics_1aafcb98ff125afca1950e7d8267bea03a"></a>

### `errors`

```cpp
std::size_t atlas::diagnostics::profile_statistics::errors {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L42)

Invalid event observations or contained capture failures.

<a name="structatlas_1_1diagnostics_1_1profile__statistics_1a24b8324578714493c1cd91aa1b5a1213"></a>

### `string_bytes`

```cpp
std::size_t atlas::diagnostics::profile_statistics::string_bytes {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L44)

Retained profiling label/result payload bytes.

