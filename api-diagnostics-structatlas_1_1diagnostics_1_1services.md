# atlas::diagnostics::services

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/diagnostics/include/atlas/diagnostics/instrumentation.hpp#L26)

Immutable optional destinations retained by their owning library instance.

## Public Attrib

<a name="structatlas_1_1diagnostics_1_1services_1a91783e1f2ded814e4745fe1ea14b5e3e"></a>

### `log`

```cpp
std::shared_ptr<logger> atlas::diagnostics::services::log
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/diagnostics/include/atlas/diagnostics/instrumentation.hpp#L28)

Optional structured logger; no implicit backend is created.

<a name="structatlas_1_1diagnostics_1_1services_1ac11e90eb2e14be765220015fa6e6a812"></a>

### `profile`

```cpp
std::shared_ptr<profiler> atlas::diagnostics::services::profile
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/diagnostics/include/atlas/diagnostics/instrumentation.hpp#L29)

Optional bounded CPU capture, shared across subsystems.

