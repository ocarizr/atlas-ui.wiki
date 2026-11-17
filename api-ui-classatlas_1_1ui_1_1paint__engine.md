# atlas::ui::paint_engine

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/98bb2841e4f7696a323287ebc03eb541bed7dfc0/libs/ui/include/atlas/ui/paint_engine.hpp#L71)

Prepare stacking/clips serially; optionally tessellate resolved disjoint ranges in jobs.

## Public Func

<a name="classatlas_1_1ui_1_1paint__engine_1ae4f646a07f0a51d6db84be68d818a36e"></a>

### `paint_engine`

```cpp
atlas::ui::paint_engine::paint_engine(jobs::job_dispatcher dispatcher, paint_limits limits={}, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/98bb2841e4f7696a323287ebc03eb541bed7dfc0/libs/ui/include/atlas/ui/paint_engine.hpp#L74)

Borrow one shared pool.

<a name="classatlas_1_1ui_1_1paint__engine_1a01ad0b13a97c78d9e714200423d0a0ab"></a>

### `~paint_engine`

```cpp
atlas::ui::paint_engine::~paint_engine()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/98bb2841e4f7696a323287ebc03eb541bed7dfc0/libs/ui/include/atlas/ui/paint_engine.hpp#L77)

Destroy on the owner outside callbacks and worker execution.

<a name="classatlas_1_1ui_1_1paint__engine_1acfc1c7f0147736cf2a4bead5b8f2e2ca"></a>

### `paint_engine`

```cpp
atlas::ui::paint_engine::paint_engine(const paint_engine &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/98bb2841e4f7696a323287ebc03eb541bed7dfc0/libs/ui/include/atlas/ui/paint_engine.hpp#L78)

Unique coordinator ownership.

<a name="classatlas_1_1ui_1_1paint__engine_1add4a8fdd3aa0d4a1a560bbbb2cceb376"></a>

### `operator=`

```cpp
paint_engine & atlas::ui::paint_engine::operator=(const paint_engine &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/98bb2841e4f7696a323287ebc03eb541bed7dfc0/libs/ui/include/atlas/ui/paint_engine.hpp#L79)

No mutable aliasing.

<a name="classatlas_1_1ui_1_1paint__engine_1afe41df82978d925d7e2ac4d69f1b630d"></a>

### `calculate`

```cpp
paint_snapshot atlas::ui::paint_engine::calculate(const element_snapshot &input, const layout_snapshot &geometry, const jobs::job_options &options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/98bb2841e4f7696a323287ebc03eb541bed7dfc0/libs/ui/include/atlas/ui/paint_engine.hpp#L80)

Join before publication.

<a name="classatlas_1_1ui_1_1paint__engine_1ac2c1f7514952c3e1a75fb1de50829d97"></a>

### `statistics`

```cpp
paint_statistics atlas::ui::paint_engine::statistics() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/98bb2841e4f7696a323287ebc03eb541bed7dfc0/libs/ui/include/atlas/ui/paint_engine.hpp#L82)

Owner-only, non-reentrant observations.

