# atlas::input

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/input/include/atlas/input/events.hpp#L11)



- [atlas::input::action_definition](api-input-structatlas_1_1input_1_1action__definition)

- [atlas::input::action_event](api-input-structatlas_1_1input_1_1action__event)

- [atlas::input::axis_modifier](api-input-classatlas_1_1input_1_1axis__modifier)

- [atlas::input::binding](api-input-structatlas_1_1input_1_1binding)

- [atlas::input::context_definition](api-input-structatlas_1_1input_1_1context__definition)

- [atlas::input::control_binding](api-input-structatlas_1_1input_1_1control__binding)

- [atlas::input::deadzone_modifier](api-input-classatlas_1_1input_1_1deadzone__modifier)

- [atlas::input::device_identity](api-input-structatlas_1_1input_1_1device__identity)

- [atlas::input::event](api-input-structatlas_1_1input_1_1event)

- [atlas::input::event_batch](api-input-structatlas_1_1input_1_1event__batch)

- [atlas::input::event_queue](api-input-classatlas_1_1input_1_1event__queue)

- [atlas::input::hold_trigger](api-input-classatlas_1_1input_1_1hold__trigger)

- [atlas::input::input_backend](api-input-classatlas_1_1input_1_1input__backend)

- [atlas::input::input_limits](api-input-structatlas_1_1input_1_1input__limits)

- [atlas::input::input_listener](api-input-classatlas_1_1input_1_1input__listener)

- [atlas::input::input_statistics](api-input-structatlas_1_1input_1_1input__statistics)

- [atlas::input::input_system](api-input-classatlas_1_1input_1_1input__system)

- [atlas::input::input_trigger](api-input-classatlas_1_1input_1_1input__trigger)

- [atlas::input::input_value](api-input-structatlas_1_1input_1_1input__value)

- [atlas::input::modifier_chain](api-input-classatlas_1_1input_1_1modifier__chain)

- [atlas::input::normalize_modifier](api-input-classatlas_1_1input_1_1normalize__modifier)

- [atlas::input::scale_modifier](api-input-classatlas_1_1input_1_1scale__modifier)

- [atlas::input::tap_trigger](api-input-classatlas_1_1input_1_1tap__trigger)

- [atlas::input::text_entry](api-input-classatlas_1_1input_1_1text__entry)

- [atlas::input::trigger_sample](api-input-structatlas_1_1input_1_1trigger__sample)

- [atlas::input::value_modifier](api-input-classatlas_1_1input_1_1value__modifier)

## Enum

<a name="events_8hpp_1aa71332a391d9e74f418ca92508c0eda2"></a>

### `device_kind`

```cpp
device_kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/input/include/atlas/input/events.hpp#L14)

Portable device families independent of SDK handles.

<a name="events_8hpp_1aa71332a391d9e74f418ca92508c0eda2a388a56dbb62a010dc26a378981346247"></a>

#### `keyboard`

Semantic key controls.

<a name="events_8hpp_1aa71332a391d9e74f418ca92508c0eda2accac8a66d468e2522611be86933cc0d9"></a>

#### `pointer`

Pointer buttons/position supplied by a backend.

<a name="events_8hpp_1aa71332a391d9e74f418ca92508c0eda2acbba9c7337cee922a53c56866814bc17"></a>

#### `gamepad`

Generic controller buttons and axes; physical backend is separate.

<a name="events_8hpp_1acf257234e4a38e9568845ab4ac186359"></a>

### `event_kind`

```cpp
event_kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/input/include/atlas/input/events.hpp#L36)

Ready packet categories and explicit loss/reset notifications.

<a name="events_8hpp_1acf257234e4a38e9568845ab4ac186359af5101b296bba7f2321940b1343b38807"></a>

#### `control_changed`

New button/axis value, including release zero.

<a name="events_8hpp_1acf257234e4a38e9568845ab4ac186359a98cb22d493b5ad1796caa467dfea496d"></a>

#### `pointer_motion`

Absolute physical client position in value.

<a name="events_8hpp_1acf257234e4a38e9568845ab4ac186359a362f47b3d511ef5c82287edc24498bbe"></a>

#### `pointer_cancel`

Cancel pointer ownership and its control states.

<a name="events_8hpp_1acf257234e4a38e9568845ab4ac186359a2bc87a68a988b97dc980bc1424aac13d"></a>

#### `pointer_leave`

Hover exit, not a button release.

<a name="events_8hpp_1acf257234e4a38e9568845ab4ac186359a9789339724945449f229414fb73846f6"></a>

#### `focus_lost`

Cancel controls from this source.

<a name="events_8hpp_1acf257234e4a38e9568845ab4ac186359a447bf0fc801d72a63ffe5be44caee107"></a>

#### `source_reset`

Overflow/source reset; cancel rather than invent release success.

<a name="events_8hpp_1acf257234e4a38e9568845ab4ac186359a39d930a590562a940ff179d845ee815b"></a>

#### `device_connected`

Device lifecycle observation.

<a name="events_8hpp_1acf257234e4a38e9568845ab4ac186359a988c1d71fff25ff1449c4bc3c3253d55"></a>

#### `device_disconnected`

Cancel this source/device's controls.

<a name="events_8hpp_1acf257234e4a38e9568845ab4ac186359a7179f894a572dd45dac7cc274dc234c4"></a>

#### `pointer_scroll`

Signed wheel notches in value; positive right/down, client position in position.

<a name="events_8hpp_1acf257234e4a38e9568845ab4ac186359ae1ba83437c55caa1b29b1d3228f2591a"></a>

#### `text_input`

Committed Unicode scalar in control; never a held physical key.

<a name="input__system_8hpp_1a3f4fc1ee0c8cb79b0e9acb3adf5b8210"></a>

### `value_type`

```cpp
value_type
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/input/include/atlas/input/input_system.hpp#L16)

Semantic action shapes independent of device representation.

<a name="input__system_8hpp_1a3f4fc1ee0c8cb79b0e9acb3adf5b8210ace50a09343724eb82df11390e2c1de18"></a>

#### `button`

OR of contributions, emitted as zero/one.

<a name="input__system_8hpp_1a3f4fc1ee0c8cb79b0e9acb3adf5b8210a1a18a7c7d8bd2a3fe062531386f05981"></a>

#### `axis1d`

Signed finite scalar.

<a name="input__system_8hpp_1a3f4fc1ee0c8cb79b0e9acb3adf5b8210a6c557d99a2416c0e283be732602bee95"></a>

#### `axis2d`

Signed finite vector.

<a name="input__system_8hpp_1acc060083900ae64123512c11041afb73"></a>

### `action_phase`

```cpp
action_phase
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/input/include/atlas/input/input_system.hpp#L24)

Interaction transitions delivered synchronously in deterministic order.

<a name="input__system_8hpp_1acc060083900ae64123512c11041afb73a3bebb2f89180b03fa5ae736665f648d9"></a>

#### `started`

Entered actuation.

<a name="input__system_8hpp_1acc060083900ae64123512c11041afb73a5fd9a718e5c073bb745cd970a6f1a5f3"></a>

#### `ongoing`

Timed interaction is waiting, at most once per dispatch.

<a name="input__system_8hpp_1acc060083900ae64123512c11041afb73ad9e6968ee6a637e12373d20379439345"></a>

#### `performed`

Trigger fired or an active performed value changed.

<a name="input__system_8hpp_1acc060083900ae64123512c11041afb73aaa8fb77e57d1ca18d593e909729871fe"></a>

#### `completed`

Normal release after performance.

<a name="input__system_8hpp_1acc060083900ae64123512c11041afb73a38881e0a24039dc2621e1d6f86cb71f7"></a>

#### `cancelled`

Reset, preemption or failed interaction recognition.

<a name="input__system_8hpp_1a489d21b1d4b40663583e45742ab693f0"></a>

### `activation_policy`

```cpp
activation_policy
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/input/include/atlas/input/input_system.hpp#L69)

Policy for controls already held when a map becomes active.

<a name="input__system_8hpp_1a489d21b1d4b40663583e45742ab693f0aae7b66f053fb9e3823f719885a5ebb14"></a>

#### `require_neutral`

Previously held controls must become neutral before activation.

<a name="input__system_8hpp_1a489d21b1d4b40663583e45742ab693f0ac392aefc2d143daa9b58df2d68752766"></a>

#### `allow_held`

Explicitly allow currently actuated controls.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2"></a>

### `key`

```cpp
key
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/input/include/atlas/input/key.hpp#L11)

ASCII digits/uppercase letters also use their ASCII value; no text/IME interpretation.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2aad921d60486366258809553a3db49a4a"></a>

#### `unknown`

Unsupported key.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2ae7f8cbd87d347be881cba92dad128518"></a>

#### `tab`

Tab semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2ae2a7106f1cc8bb1e1318df70aa0a3540"></a>

#### `enter`

Enter semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2ae0ebc3c409070d07f1df0f2f4132509e"></a>

#### `escape`

Escape semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2aff2364a0be3d20e46cc69efb36afe9a5"></a>

#### `space`

Space semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a449398d4deaf1d351d343bd0b63dbe62"></a>

#### `digit_0`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a03858198ddcf9c434fc73fddb1c3dd07"></a>

#### `digit_1`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a2348560c4e5eb8b4ada6e4ded462b1c8"></a>

#### `digit_2`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a5ab7e3c4f590175cf69a2ef77c783f49"></a>

#### `digit_3`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2aad81cf8d5aee7f71ed2e2f13575c47c2"></a>

#### `digit_4`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a3b88a597a4244ae7ebdae9a2c088fdd8"></a>

#### `digit_5`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a4d76c9eebd00f7bd7f71ea5a6a9c9e70"></a>

#### `digit_6`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a0b94b0bb04f0b90760d84abc8eb2ac7f"></a>

#### `digit_7`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a39a658ab4464a3069e3096f4cfbaf188"></a>

#### `digit_8`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a09446bb1b662cc40fa46d2821f38dbc9"></a>

#### `digit_9`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a0cc175b9c0f1b6a831c399e269772661"></a>

#### `a`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a92eb5ffee6ae2fec3ad71c777531578f"></a>

#### `b`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a4a8a08f09d37b73795649038408b5f33"></a>

#### `c`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a8277e0910d750195b448797616e091ad"></a>

#### `d`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2ae1671797c52e15f763380b45e841ec32"></a>

#### `e`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a8fa14cdd754f91cc6554c9e71929cce7"></a>

#### `f`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2ab2f5ff47436671b6e533d8dc3614845d"></a>

#### `g`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a2510c39011c5be704182423e3a695e91"></a>

#### `h`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a865c0c0b4ab0e063e5caa3387c1a8741"></a>

#### `i`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a363b122c528f54df4a0446b6bab05515"></a>

#### `j`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a8ce4b16b22b58894aa86c421e8759df3"></a>

#### `k`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a2db95e8e1a9267b7a1188556b2013b33"></a>

#### `l`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a6f8f57715090da2632453988d9a1501b"></a>

#### `m`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a7b8b965ad4bca0e41ab51de7b31363a1"></a>

#### `n`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2ad95679752134a2d9eb61dbd7b91c4bcc"></a>

#### `o`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a83878c91171338902e0fe0fb97a8c47a"></a>

#### `p`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a7694f4a66316e53c8cdd9d9954bd611d"></a>

#### `q`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a4b43b0aee35624cd95b910189b3dc231"></a>

#### `r`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a03c7c0ace395d80182db07ae2c30f034"></a>

#### `s`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2ae358efa489f58062f10dd7316b65649e"></a>

#### `t`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a7b774effe4a349c6dd82ad4f4f21d34c"></a>

#### `u`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a9e3669d19b675bd57058fd4664205d2a"></a>

#### `v`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2af1290186a5d0b1ceab27f4e77c0c5d68"></a>

#### `w`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a9dd4e461268c8034f5c8564e155c67a6"></a>

#### `x`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a415290769594460e2e485922904f345d"></a>

#### `y`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2afbade9e36a3f36d3d676c1b808451dd7"></a>

#### `z`

ASCII semantic identifier.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a811882fecd5c7618d7099ebbd39ea254"></a>

#### `left`

Left navigation.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a7c4f29407893c334a6cb7a87bf045c0d"></a>

#### `right`

Right navigation.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a46c48bec0d282018b9d167eef7711b2c"></a>

#### `up`

Up navigation.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a74e8333ad11685ff3bdae589c8f6e34d"></a>

#### `down`

Down navigation.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a106a6c241b8797f52e1e77317b96a201"></a>

#### `home`

Home navigation.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a7f021a1415b86f2d013b2618fb31ae53"></a>

#### `end`

End navigation.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a5528770f4bce9c9b0ce9bbb8645aef45"></a>

#### `backspace`

Backward deletion intent.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a26eb25b14d930f9d5f59b2c50798a9a4"></a>

#### `erase`

Forward deletion intent.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2a2ab64f4ee279e5baf7ab7059b15e6d12"></a>

#### `shift`

Portable Shift modifier for ordered reverse navigation.

<a name="key_8hpp_1af45519c0d4bccc080de97835ec6554d2afc5364bf9dbfa34954526becad136d4b"></a>

#### `control`

Portable Control modifier for editor shortcuts.

<a name="processors_8hpp_1a6458bc66d5dd353cef0e96b914f4ad4e"></a>

### `trigger_decision`

```cpp
trigger_decision
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/input/include/atlas/input/processors.hpp#L77)

One recognition result from a caller-clock interaction sample.

<a name="processors_8hpp_1a6458bc66d5dd353cef0e96b914f4ad4eaf4081916a1eac690d982fb9da667dd8c"></a>

#### `perform`

Activate now.

<a name="processors_8hpp_1a6458bc66d5dd353cef0e96b914f4ad4ea49256b9819abacbb8e6e031a03abe81b"></a>

#### `wait`

Still recognizing the interaction.

<a name="processors_8hpp_1a6458bc66d5dd353cef0e96b914f4ad4ea6bfaf02d9f3b165809fb7f056665a6bd"></a>

#### `reject`

Cancel this actuation until neutral.

<a name="text__entry_8hpp_1a182646cbbee468dffb8ea4ca2296ec1a"></a>

### `text_motion`

```cpp
text_motion
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/input/include/atlas/input/text_entry.hpp#L13)

Logical editing motions in scalar order.

<a name="text__entry_8hpp_1a182646cbbee468dffb8ea4ca2296ec1aa811882fecd5c7618d7099ebbd39ea254"></a>

#### `left`

Previous scalar or leading edge of selection.

<a name="text__entry_8hpp_1a182646cbbee468dffb8ea4ca2296ec1aa7c4f29407893c334a6cb7a87bf045c0d"></a>

#### `right`

Next scalar or trailing edge of selection.

<a name="text__entry_8hpp_1a182646cbbee468dffb8ea4ca2296ec1aaea2b2676c28c0db26d39331a336c6b92"></a>

#### `start`

Start of the draft.

<a name="text__entry_8hpp_1a182646cbbee468dffb8ea4ca2296ec1aa7f021a1415b86f2d013b2618fb31ae53"></a>

#### `end`

End of the draft.

<a name="text__entry_8hpp_1a63d44f4d9659bbffe6f4a91e7fdd54da"></a>

### `text_lines`

```cpp
text_lines
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/input/include/atlas/input/text_entry.hpp#L22)

Line-break policy for newly admitted text.

<a name="text__entry_8hpp_1a63d44f4d9659bbffe6f4a91e7fdd54daadd5c07036f2975ff4bce568b6511d3bc"></a>

#### `single`

Reject newline and other control characters.

<a name="text__entry_8hpp_1a63d44f4d9659bbffe6f4a91e7fdd54daace495ab8d79db0d37413d8e95b54e606"></a>

#### `multiple`

Admit tabs and line breaks; normalize CRLF and CR to LF.

## Typedef

<a name="input__system_8hpp_1a05dd0ba2f8dda0781cbce03dd35ea3e2"></a>

### `action_id`

```cpp
using atlas::input::action_id = std::uint32_t
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/input/include/atlas/input/input_system.hpp#L12)

Explicit nonzero semantic identity, not a physical key.

<a name="input__system_8hpp_1aac4eb99e55bbbba02cfbbb5fd33ef2b4"></a>

### `context_id`

```cpp
using atlas::input::context_id = std::uint32_t
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/input/include/atlas/input/input_system.hpp#L13)

Explicit nonzero map identity.

