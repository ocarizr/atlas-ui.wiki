# atlas::application

[Library index](library-application)

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/application/include/atlas/application/entry_point.hpp#L10)



## Enum

<a name="entry__point_8hpp_1a905a1621dd82177c2decf287a4240b06"></a>

### `application_kind`

```cpp
application_kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/application/include/atlas/application/entry_point.hpp#L13)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/application/include/atlas/application/entry_point.hpp#L23)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/application/include/atlas/application/entry_point.hpp#L37)

Compose the selected executable's services and return its bootstrap/smoke-test exit status.

- **kind**: Runtime application or content-tool composition root.

- **argc**: Number of process arguments, including the executable name.

- **argv**: Borrowed process argument vector valid for the duration of this entry point.

<a name="entry__point_8hpp_1a066a16a5909d50ce12de5bf3d6942611"></a>

### `run_tool`

```cpp
int atlas::application::run_tool(tool_kind kind, int argc, char **argv)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/application/include/atlas/application/entry_point.hpp#L44)

Validate tool arguments and report commands not implemented by the content-tool bootstrap.

- **kind**: Runtime application or content-tool composition root.

- **argc**: Number of process arguments, including the executable name.

- **argv**: Borrowed process argument vector valid for the duration of this entry point.

