# atlas::ui_content::flow_load

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/3ff503657db45a632a74d94c4ef3697e2b4a71ed/libs/ui_content/include/atlas/ui_content/flow.hpp#L121)

Host seam for ready assets or controlled deterministic tests.

## Public Func

<a name="classatlas_1_1ui__content_1_1flow__load_1aba33617ca035ac77a1f3b8d4ed861bd4"></a>

### `~flow_load`

```cpp
virtual atlas::ui_content::flow_load::~flow_load()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3ff503657db45a632a74d94c4ef3697e2b4a71ed/libs/ui_content/include/atlas/ui_content/flow.hpp#L124)

Cancel or abandon I/O without entering mutable UI.

<a name="classatlas_1_1ui__content_1_1flow__load_1a71d257b39ff2c347e4f384773a330b80"></a>

### `poll`

```cpp
virtual std::unique_ptr< instance > atlas::ui_content::flow_load::poll()=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3ff503657db45a632a74d94c4ef3697e2b4a71ed/libs/ui_content/include/atlas/ui_content/flow.hpp#L126)

On owner, return null while pending; otherwise return a private screen or throw.

