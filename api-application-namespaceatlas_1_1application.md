# atlas::application

[Library index](library-application)

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/application/include/atlas/application/entry_point.hpp#L10)



- [atlas::application::project_descriptor](api-application-classatlas_1_1application_1_1project__descriptor)

## Enum

<a name="entry__point_8hpp_1a905a1621dd82177c2decf287a4240b06"></a>

### `application_kind`

```cpp
application_kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/application/include/atlas/application/entry_point.hpp#L13)

Application composition root selected by the executable entry point.

<a name="entry__point_8hpp_1a905a1621dd82177c2decf287a4240b06ac8d46d341bea4fd5bff866a65ff8aea9"></a>

#### `game`

Runtime application composition root; gameplay is outside the current bootstrap scope.

<a name="entry__point_8hpp_1a905a1621dd82177c2decf287a4240b06a5aee9dbd2a188839105073571bee1b1f"></a>

#### `editor`

Editor application composition root sharing runtime libraries.

<a name="entry__point_8hpp_1abd241b9c52ae64cf70b73d743765c551"></a>

### `tool_kind`

```cpp
tool_kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/application/include/atlas/application/entry_point.hpp#L23)

Content-tool bootstrap selected by its executable entry point.

<a name="entry__point_8hpp_1abd241b9c52ae64cf70b73d743765c551ae3e90fd6d2a7c4661a1a3acf2f60bc6d"></a>

#### `cook`

Content cooking command bootstrap.

<a name="entry__point_8hpp_1abd241b9c52ae64cf70b73d743765c551aefe90a8e604a7c840e88d03a67f6b7d8"></a>

#### `package`

Content packaging command bootstrap.

## Func

<a name="entry__point_8hpp_1a58cdc3fbaf6db1dd20b26c67668d8997"></a>

### `run_application`

```cpp
int atlas::application::run_application(application_kind kind, int argc, char **argv)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/application/include/atlas/application/entry_point.hpp#L37)

Compose the selected executable's services and return its bootstrap/smoke-test exit status.

- **kind**: Runtime application or content-tool composition root.

- **argc**: Number of process arguments, including the executable name.

- **argv**: Borrowed process argument vector valid for the duration of this entry point.

<a name="entry__point_8hpp_1a066a16a5909d50ce12de5bf3d6942611"></a>

### `run_tool`

```cpp
int atlas::application::run_tool(tool_kind kind, int argc, char **argv)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/application/include/atlas/application/entry_point.hpp#L44)

Validate tool arguments and report commands not implemented by the content-tool bootstrap.

- **kind**: Runtime application or content-tool composition root.

- **argc**: Number of process arguments, including the executable name.

- **argv**: Borrowed process argument vector valid for the duration of this entry point.

<a name="project__descriptor_8hpp_1a0ef22d6e9fad8f1f017c3f416c235a9e"></a>

### `authorize_project_path`

```cpp
std::filesystem::path atlas::application::authorize_project_path(const std::filesystem::path &root, const std::filesystem::path &path)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/application/include/atlas/application/project_descriptor.hpp#L58)

Require a descendant and reject traversal, symlinks, and reparse aliases.

<a name="project__descriptor_8hpp_1a370c0a3b05d7f0a9974b840045878f60"></a>

### `authorize_project_source`

```cpp
std::filesystem::path atlas::application::authorize_project_source(const project_descriptor &project, std::string_view key, const std::filesystem::path &path)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/application/include/atlas/application/project_descriptor.hpp#L61)

Authorize an asset path by its resolved type root, including the path from project root.

<a name="project__descriptor_8hpp_1ab99abe3ce4f15b773fe8ac562ad73a88"></a>

### `parse_project_descriptor`

```cpp
project_descriptor atlas::application::parse_project_descriptor(std::string_view source, const std::filesystem::path &descriptor)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/application/include/atlas/application/project_descriptor.hpp#L66)

Validate schema, ownership, and the available filesystem metadata without writes.

Allow the parser to populate the layout only after validating its fields.

<a name="project__descriptor_8hpp_1a1611af890b067f5f525d29f8e5433948"></a>

### `load_project_descriptor`

```cpp
project_descriptor atlas::application::load_project_descriptor(const std::filesystem::path &descriptor)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/application/include/atlas/application/project_descriptor.hpp#L69)

Read bounded bootstrap metadata from the explicitly selected descriptor.

