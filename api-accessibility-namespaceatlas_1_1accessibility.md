# atlas::accessibility

[Library index](library-accessibility)

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/accessibility/include/atlas/accessibility/channel.hpp#L12)



- [atlas::accessibility::identity](api-accessibility-structatlas_1_1accessibility_1_1identity)

- [atlas::accessibility::rectangle](api-accessibility-structatlas_1_1accessibility_1_1rectangle)

- [atlas::accessibility::node](api-accessibility-structatlas_1_1accessibility_1_1node)

- [atlas::accessibility::request](api-accessibility-structatlas_1_1accessibility_1_1request)

- [atlas::accessibility::limits](api-accessibility-structatlas_1_1accessibility_1_1limits)

- [atlas::accessibility::snapshot](api-accessibility-classatlas_1_1accessibility_1_1snapshot)

- [atlas::accessibility::channel](api-accessibility-classatlas_1_1accessibility_1_1channel)

## Enum

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10c"></a>

### `role`

```cpp
role
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/accessibility/include/atlas/accessibility/channel.hpp#L23)

Semantic meaning, independent of geometry, painting and physical input.

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10cadb0f6f37ebeb6ea09489124345af2a45"></a>

#### `group`

Meaningful container.

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10ca1cb251ec0d568de6a929b520c4aed8d1"></a>

#### `text`

Readable static content.

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10ca78805a221a988e79ef3f42d7c5bfd418"></a>

#### `image`

Meaningful image; decorative images are omitted.

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10cace50a09343724eb82df11390e2c1de18"></a>

#### `button`

Invokable control.

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10caf1c4a1f939815478af77dfae973dc4cb"></a>

#### `tab_group`

Selection container.

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10cae7f8cbd87d347be881cba92dad128518"></a>

#### `tab`

Selectable tab.

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10ca10ae9fc7d453b0dd525d0edf2ede7961"></a>

#### `list`

Item container.

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10ca172de35339063c0e14aacd028e9ccec4"></a>

#### `list_item`

Selectable item.

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10ca9fced129522f128b2445a41fb0b6ef9f"></a>

#### `checkbox`

Checked-state control.

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10ca10bf08f0bbd6689475be65b4ae441bd9"></a>

#### `slider`

Numeric value control.

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10cae032c7cd01108ae44b508a4089104e0c"></a>

#### `scroll_container`

Scrollable viewport.

<a name="channel_8hpp_1ae005c964745d99b28dea49fbf113e696"></a>

### `action`

```cpp
action
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/accessibility/include/atlas/accessibility/channel.hpp#L75)

Only advertised actions can enter the owner queue.

<a name="channel_8hpp_1ae005c964745d99b28dea49fbf113e696a1818d506396d77b3d035f719885c4cd1"></a>

#### `focus`

Change input focus without activation.

<a name="channel_8hpp_1ae005c964745d99b28dea49fbf113e696a5fb833d20ef9f93596f4117a81523536"></a>

#### `invoke`

Perform the existing semantic activation.

<a name="channel_8hpp_1ae005c964745d99b28dea49fbf113e696a99938282f04071859941e18f16efcf42"></a>

#### `select`

Select a tab/item through its authored action.

<a name="channel_8hpp_1ae005c964745d99b28dea49fbf113e696aabdf882c25e08d9ba219fe33f17591fe"></a>

#### `reveal`

Request existing scroll ensure-visible behavior.

## Func

<a name="channel_8hpp_1aacf56fab51462d250ac86a593965f51b"></a>

### `validate`

```cpp
void atlas::accessibility::validate(std::span< const node > nodes, limits bounds)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/accessibility/include/atlas/accessibility/channel.hpp#L127)

Hierarchy, numeric and text checks.

<a name="channel_8hpp_1ad0e738c54c360e81634942986ccfa9d9"></a>

### `supports`

```cpp
bool atlas::accessibility::supports(const node &source, action operation) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/accessibility/include/atlas/accessibility/channel.hpp#L128)

State-aware capability check.

