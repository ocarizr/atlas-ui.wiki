# atlas::diagnostics::operation_label

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/a701da20aeffc671d5b15cf53049422e4ac4286c/libs/diagnostics/include/atlas/diagnostics/instrumentation.hpp#L43)

Stable borrowed operation identity, separate from its optional capture destination.

## Public Attrib

<a name="structatlas_1_1diagnostics_1_1operation__label_1ab46a9c540076412097037184bd96d0d0"></a>

### `name`

```cpp
std::string_view atlas::diagnostics::operation_label::name
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a701da20aeffc671d5b15cf53049422e4ac4286c/libs/diagnostics/include/atlas/diagnostics/instrumentation.hpp#L45)

Operation name; its storage must outlive the scope.

<a name="structatlas_1_1diagnostics_1_1operation__label_1a46e2ecb8d7de1fbf38f86b6dd95ecd68"></a>

### `category`

```cpp
std::string_view atlas::diagnostics::operation_label::category
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a701da20aeffc671d5b15cf53049422e4ac4286c/libs/diagnostics/include/atlas/diagnostics/instrumentation.hpp#L46)

CPU grouping; its storage must outlive the scope.

