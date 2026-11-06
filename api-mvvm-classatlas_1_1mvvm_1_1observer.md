# atlas::mvvm::observer

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/mvvm/include/atlas/mvvm/view_model.hpp#L28)

Unique serial mutation owner.

Retained observer; heavy work belongs to later joined phases.

## Public Func

<a name="classatlas_1_1mvvm_1_1observer_1a04d66d0a0b03d4568484ccee695c9411"></a>

### `~observer`

```cpp
virtual atlas::mvvm::observer::~observer()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/mvvm/include/atlas/mvvm/view_model.hpp#L31)

Release on the owner after subscription cleanup.

<a name="classatlas_1_1mvvm_1_1observer_1ac07db846e77d8e3817f5d8c2bcc9116b"></a>

### `on_notify`

```cpp
virtual void atlas::mvvm::observer::on_notify(const notification &event, view_model &model)=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/mvvm/include/atlas/mvvm/view_model.hpp#L33)

Read committed state and enqueue subsequent bounded demands.

Read committed values and enqueue demands without recursively flushing.

