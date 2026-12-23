# atlas::ui::layout_engine

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/ui/include/atlas/ui/layout_engine.hpp#L37)

Owner-only coordinator borrowing the application's persistent pool.

## Public Func

<a name="classatlas_1_1ui_1_1layout__engine_1ac8c2205bfb81cc7a6671e8ea431cbc68"></a>

### `layout_engine`

```cpp
atlas::ui::layout_engine::layout_engine(jobs::job_dispatcher dispatcher, layout_limits limits={}, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/ui/include/atlas/ui/layout_engine.hpp#L40)

Reserve metadata.

<a name="classatlas_1_1ui_1_1layout__engine_1a152dd81f3fe5b0c5d0b9d91163561f19"></a>

### `~layout_engine`

```cpp
atlas::ui::layout_engine::~layout_engine()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/ui/include/atlas/ui/layout_engine.hpp#L43)

Destroy on the owner outside callbacks.

<a name="classatlas_1_1ui_1_1layout__engine_1abd379e60ac674835ab858a0c70db5c54"></a>

### `layout_engine`

```cpp
atlas::ui::layout_engine::layout_engine(const layout_engine &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/ui/include/atlas/ui/layout_engine.hpp#L44)

One cache owner.

<a name="classatlas_1_1ui_1_1layout__engine_1a6526e13b9fadf6ee4cf2977d8927be6a"></a>

### `operator=`

```cpp
layout_engine & atlas::ui::layout_engine::operator=(const layout_engine &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/ui/include/atlas/ui/layout_engine.hpp#L45)

Never alias cache mutation.

<a name="classatlas_1_1ui_1_1layout__engine_1a6706e9b16054a3f358d37e0e76ab7779"></a>

### `calculate`

```cpp
layout_snapshot atlas::ui::layout_engine::calculate(const element_snapshot &snapshot, const jobs::job_options &options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/ui/include/atlas/ui/layout_engine.hpp#L47)

Return complete immutable geometry.

<a name="classatlas_1_1ui_1_1layout__engine_1afcc48b6b49532cd5494942e473f58d78"></a>

### `update`

```cpp
layout_snapshot atlas::ui::layout_engine::update(element_tree &tree, layout_rect viewport, const jobs::job_options &options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/ui/include/atlas/ui/layout_engine.hpp#L50)

Capture, calculate and publish.

<a name="classatlas_1_1ui_1_1layout__engine_1a5326f88298fb53aa31c6cda810ad6c25"></a>

### `statistics`

```cpp
layout_statistics atlas::ui::layout_engine::statistics() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/ui/include/atlas/ui/layout_engine.hpp#L52)

Owner-only, non-reentrant observations.

