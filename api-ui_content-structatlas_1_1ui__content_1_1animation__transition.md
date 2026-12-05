# atlas::ui_content::animation_transition

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/04f54e94794f83d9316894f866ff911998a126c1/libs/ui_content/include/atlas/ui_content/animation.hpp#L119)

Fixed state-to-state cross-fade parameters.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1animation__transition_1a02264e0486927759c3565fb0cbae7379"></a>

### `duration`

```cpp
animation_time atlas::ui_content::animation_transition::duration {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/04f54e94794f83d9316894f866ff911998a126c1/libs/ui_content/include/atlas/ui_content/animation.hpp#L121)

Positive duration in host time.

<a name="structatlas_1_1ui__content_1_1animation__transition_1abe3a8e38f66320f59e06b2b255ed258a"></a>

### `curve`

```cpp
animation_curve atlas::ui_content::animation_transition::curve = animation_curve::smoothstep
```

[Source](https://github.com/ocarizr/atlas-ui/blob/04f54e94794f83d9316894f866ff911998a126c1/libs/ui_content/include/atlas/ui_content/animation.hpp#L122)

Interpolation between poses.

<a name="structatlas_1_1ui__content_1_1animation__transition_1aec2b656fd5f0433f0a3e29ef336b11a4"></a>

### `controls`

```cpp
std::array<float, 2> atlas::ui_content::animation_transition::controls {0.33333334f, 0.66666669f}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/04f54e94794f83d9316894f866ff911998a126c1/libs/ui_content/include/atlas/ui_content/animation.hpp#L123)

Normalized cubic value controls.

