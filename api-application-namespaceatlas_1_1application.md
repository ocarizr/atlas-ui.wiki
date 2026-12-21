# atlas::application

[Library index](library-application)

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/application/include/atlas/application/bundle_settings.hpp#L10)



- [atlas::application::bundle_settings](api-application-structatlas_1_1application_1_1bundle__settings)

- [atlas::application::project_descriptor](api-application-classatlas_1_1application_1_1project__descriptor)

## Enum

<a name="entry__point_8hpp_1a905a1621dd82177c2decf287a4240b06"></a>

### `application_kind`

```cpp
application_kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/application/include/atlas/application/entry_point.hpp#L13)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/application/include/atlas/application/entry_point.hpp#L23)

Content-tool bootstrap selected by its executable entry point.

<a name="entry__point_8hpp_1abd241b9c52ae64cf70b73d743765c551ae3e90fd6d2a7c4661a1a3acf2f60bc6d"></a>

#### `cook`

Content cooking command bootstrap.

<a name="entry__point_8hpp_1abd241b9c52ae64cf70b73d743765c551aefe90a8e604a7c840e88d03a67f6b7d8"></a>

#### `package`

Content packaging command bootstrap.

## Func

<a name="bundle__settings_8hpp_1a90f0e29150b3d7a51ae6b1094ae9e45d"></a>

### `bundle_settings_path`

```cpp
std::filesystem::path atlas::application::bundle_settings_path(const project_descriptor &project)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/application/include/atlas/application/bundle_settings.hpp#L26)

Resolve the reserved settings path through project authorization.

<a name="bundle__settings_8hpp_1af5e5f0161905202089028ea31e6292a6"></a>

### `parse_bundle_settings`

```cpp
bundle_settings atlas::application::parse_bundle_settings(std::string_view yaml)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/application/include/atlas/application/bundle_settings.hpp#L28)

Parse the versioned policy without accepting secret material.

<a name="bundle__settings_8hpp_1a3ac0fce692f73117853f03273c39bb16"></a>

### `write_bundle_settings`

```cpp
std::string atlas::application::write_bundle_settings(const bundle_settings &settings)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/application/include/atlas/application/bundle_settings.hpp#L30)

Serialize a validated policy for editor publication.

<a name="bundle__settings_8hpp_1ad583d0f24b0ce2a7f9108204488cc7c3"></a>

### `load_bundle_settings`

```cpp
bundle_settings atlas::application::load_bundle_settings(const project_descriptor &project)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/application/include/atlas/application/bundle_settings.hpp#L32)

Read the public policy or return the disabled default.

<a name="bundle__settings_8hpp_1a955133c998cb3f0e4cbb8b3dfa2d8dc2"></a>

### `project_bundle_keys`

```cpp
asset_crypto::key_provider atlas::application::project_bundle_keys(assets::namespace_id space)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/application/include/atlas/application/bundle_settings.hpp#L35)

Resolve credentials provisioned for this project by the process host or OS vault.

<a name="bundle__settings_8hpp_1a1a186d45f8968cab1e4276c58731ecdf"></a>

### `provision_bundle_key`

```cpp
void atlas::application::provision_bundle_key(assets::namespace_id space, asset_crypto::key_id id, const asset_crypto::secret &key)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/application/include/atlas/application/bundle_settings.hpp#L37)

Provision a new version in the OS vault. Existing IDs cannot be overwritten.

<a name="bundle__settings_8hpp_1acc94302257a6a99e767db34c211df035"></a>

### `decode_bundle_key`

```cpp
void atlas::application::decode_bundle_key(std::string_view hex, asset_crypto::secret &key)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/application/include/atlas/application/bundle_settings.hpp#L40)

Parse exactly 64 hex digits from a masked or externally provisioned credential.

<a name="bundle__settings_8hpp_1ae972f748ab2f1ea1ac358aef98f8f7d8"></a>

### `parse_key_id`

```cpp
asset_crypto::key_id atlas::application::parse_key_id(std::string_view text)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/application/include/atlas/application/bundle_settings.hpp#L42)

Parse a strictly positive unsigned 32-bit credential version.

<a name="entry__point_8hpp_1a58cdc3fbaf6db1dd20b26c67668d8997"></a>

### `run_application`

```cpp
int atlas::application::run_application(application_kind kind, int argc, char **argv)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/application/include/atlas/application/entry_point.hpp#L37)

Compose the selected executable's services and return its bootstrap/smoke-test exit status.

- **kind**: Runtime application or content-tool composition root.

- **argc**: Number of process arguments, including the executable name.

- **argv**: Borrowed process argument vector valid for the duration of this entry point.

<a name="entry__point_8hpp_1a066a16a5909d50ce12de5bf3d6942611"></a>

### `run_tool`

```cpp
int atlas::application::run_tool(tool_kind kind, int argc, char **argv)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/application/include/atlas/application/entry_point.hpp#L44)

Validate tool arguments and report commands not implemented by the content-tool bootstrap.

- **kind**: Runtime application or content-tool composition root.

- **argc**: Number of process arguments, including the executable name.

- **argv**: Borrowed process argument vector valid for the duration of this entry point.

<a name="project__descriptor_8hpp_1a0ef22d6e9fad8f1f017c3f416c235a9e"></a>

### `authorize_project_path`

```cpp
std::filesystem::path atlas::application::authorize_project_path(const std::filesystem::path &root, const std::filesystem::path &path)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/application/include/atlas/application/project_descriptor.hpp#L58)

Require a descendant and reject traversal, symlinks, and reparse aliases.

<a name="project__descriptor_8hpp_1a370c0a3b05d7f0a9974b840045878f60"></a>

### `authorize_project_source`

```cpp
std::filesystem::path atlas::application::authorize_project_source(const project_descriptor &project, std::string_view key, const std::filesystem::path &path)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/application/include/atlas/application/project_descriptor.hpp#L61)

Authorize an asset path by its resolved type root, including the path from project root.

<a name="project__descriptor_8hpp_1ab99abe3ce4f15b773fe8ac562ad73a88"></a>

### `parse_project_descriptor`

```cpp
project_descriptor atlas::application::parse_project_descriptor(std::string_view source, const std::filesystem::path &descriptor)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/application/include/atlas/application/project_descriptor.hpp#L66)

Validate schema, ownership, and the available filesystem metadata without writes.

Allow the parser to populate the layout only after validating its fields.

<a name="project__descriptor_8hpp_1a1611af890b067f5f525d29f8e5433948"></a>

### `load_project_descriptor`

```cpp
project_descriptor atlas::application::load_project_descriptor(const std::filesystem::path &descriptor)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/application/include/atlas/application/project_descriptor.hpp#L69)

Read bounded bootstrap metadata from the explicitly selected descriptor.

