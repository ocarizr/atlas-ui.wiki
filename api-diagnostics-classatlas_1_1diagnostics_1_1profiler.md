# atlas::diagnostics::profiler

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L89)

Explicit bounded steady-clock capture whose owning snapshots serialize to Chrome Trace Event JSON.

Recording is bounded and changes timings. Inspect pending/loss/error metadata where applicable; a capture is not proof of deterministic scheduling or race freedom.

## Public Type

<a name="classatlas_1_1diagnostics_1_1profiler_1a9433049a6b6d877d6a7289b770b5325b"></a>

### `clock`

```cpp
using atlas::diagnostics::profiler::clock = std::chrono::steady_clock
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L93)

Steady clock used to measure elapsed profiling intervals.

## Public Func

<a name="classatlas_1_1diagnostics_1_1profiler_1a48354050cf309e4c417fd55765ef8139"></a>

### `profiler`

```cpp
atlas::diagnostics::profiler::profiler(profiling_options options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L97)

Create an empty bounded steady-clock event capture with explicit configuration.

- **options**: Explicit validated configuration/policy for this instance.

<a name="classatlas_1_1diagnostics_1_1profiler_1ac437edbce8eb9d6bedefb163ecdc0d25"></a>

### `~profiler`

```cpp
atlas::diagnostics::profiler::~profiler()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L99)

Release retained capture storage.

<a name="classatlas_1_1diagnostics_1_1profiler_1ac59f876b8305fcf40db4c9fffbdf20c9"></a>

### `profiler`

```cpp
atlas::diagnostics::profiler::profiler(const profiler &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L101)

Captures cannot be copied.

<a name="classatlas_1_1diagnostics_1_1profiler_1a7aa12b8673f4d57ccd1f4994527daa77"></a>

### `operator=`

```cpp
profiler & atlas::diagnostics::profiler::operator=(const profiler &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L103)

Captures cannot be reassigned.

<a name="classatlas_1_1diagnostics_1_1profiler_1aa33202116440121c5db38f0adc8b4c2a"></a>

### `enabled`

```cpp
bool atlas::diagnostics::profiler::enabled() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L105)

Read immutable capture enablement without taking the event mutex.

<a name="classatlas_1_1diagnostics_1_1profiler_1a6265d0115fb4bb2b35f9aad227b63b01"></a>

### `duration`

```cpp
bool atlas::diagnostics::profiler::duration(std::string_view name, std::string_view category, clock::time_point start, clock::time_point end, event_context context={}, std::thread::id thread=std::this_thread::get_id()) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L114)

Record a validated steady-clock execution interval on the original execution thread.

- **name**: Nonempty UTF-8 event name, copied on admission.

- **category**: UTF-8 grouping label; empty is allowed.

- **start**: Steady-clock start at or after this profiler's creation.

- **end**: Steady-clock end not preceding start.

- **context**: Optional borrowed correlation metadata copied during capture.

- **thread**: Original execution thread to attribute the measured body interval.

<a name="classatlas_1_1diagnostics_1_1profiler_1a9291212a057cfd3f4b5e348349a7e2f1"></a>

### `instant`

```cpp
bool atlas::diagnostics::profiler::instant(std::string_view name, std::string_view category, event_context context={}) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L122)

Record a point-in-time observation without implying an execution interval.

- **name**: Nonempty UTF-8 event name, copied on admission.

- **category**: UTF-8 grouping label; empty is allowed.

- **context**: Optional borrowed correlation metadata copied during capture.

<a name="classatlas_1_1diagnostics_1_1profiler_1a17d9056cb5d29103ffb2070205b5d4d0"></a>

### `counter`

```cpp
bool atlas::diagnostics::profiler::counter(std::string_view name, std::string_view category, double value) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L129)

Record a numeric event in the profiling timeline; this is not metric aggregation.

- **name**: Nonempty UTF-8 event name, copied on admission.

- **category**: UTF-8 grouping label; empty is allowed.

- **value**: Finite numeric trace observation; negative values are allowed.

<a name="classatlas_1_1diagnostics_1_1profiler_1a96c6996b79012a45d4b2d0bd859ee409"></a>

### `flow`

```cpp
bool atlas::diagnostics::profiler::flow(std::string_view name, std::string_view category, clock::time_point at, flow_phase phase, event_context context, std::thread::id thread=std::this_thread::get_id()) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L133)

Record one causal endpoint at an explicit steady-clock instant.

Context requires a nonzero id and nonempty origin to namespace the flow. Both endpoints use the same name/category/origin/id. Inspect loss counts for partial flows.

<a name="classatlas_1_1diagnostics_1_1profiler_1a283b011d8f685eeb69393d235e8d2285"></a>

### `statistics`

```cpp
profile_statistics atlas::diagnostics::profiler::statistics() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L137)

Return an observational snapshot of this instance's counters without resetting them.

<a name="classatlas_1_1diagnostics_1_1profiler_1abfda2c7f646f5894060f625283deb03d"></a>

### `clear`

```cpp
void atlas::diagnostics::profiler::clear()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L139)

Clear events/tracks and counts while retaining the epoch and event capacity.

<a name="classatlas_1_1diagnostics_1_1profiler_1a69f2db750194b2e5ef8b564fb3cecf86"></a>

### `write_chrome_trace`

```cpp
void atlas::diagnostics::profiler::write_chrome_trace(std::ostream &output) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L141)

Takes an owning snapshot before writing. Storage and stream lifetime belong to the caller.

