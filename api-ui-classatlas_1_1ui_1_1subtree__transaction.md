# atlas::ui::subtree_transaction

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/subtree_transaction.hpp#L12)

Stage a bounded tree and input table between frames; borrows both owners until destruction.

## Public Func

<a name="classatlas_1_1ui_1_1subtree__transaction_1a1dfa00d95b7bd4fdf81c3c0483247c20"></a>

### `subtree_transaction`

```cpp
atlas::ui::subtree_transaction::subtree_transaction(element_tree &tree, input_session &input)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/subtree_transaction.hpp#L16)

Require matching idle owners before cloning their bounded publication state.

<a name="classatlas_1_1ui_1_1subtree__transaction_1a0d2e01798d96dc115a68238d5d98d23b"></a>

### `~subtree_transaction`

```cpp
atlas::ui::subtree_transaction::~subtree_transaction()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/subtree_transaction.hpp#L17)

Discard unpublished state and release both owner guards.

<a name="classatlas_1_1ui_1_1subtree__transaction_1ac47f7998a10fdf47790cbf7d722bec8e"></a>

### `subtree_transaction`

```cpp
atlas::ui::subtree_transaction::subtree_transaction(const subtree_transaction &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/subtree_transaction.hpp#L18)

One publication authority.

<a name="classatlas_1_1ui_1_1subtree__transaction_1a88a22e40b61695b9b52469042879c02c"></a>

### `operator=`

```cpp
subtree_transaction & atlas::ui::subtree_transaction::operator=(const subtree_transaction &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/subtree_transaction.hpp#L19)

Never alias staging.

<a name="classatlas_1_1ui_1_1subtree__transaction_1a366e3a4eea520ce1893aab210811ccaa"></a>

### `tree`

```cpp
element_tree & atlas::ui::subtree_transaction::tree()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/subtree_transaction.hpp#L20)

Borrow the private draft until commit; never retain its reference.

<a name="classatlas_1_1ui_1_1subtree__transaction_1a3a14a945d6bdb0ea52f27862e30282e6"></a>

### `input`

```cpp
input_session & atlas::ui::subtree_transaction::input()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/subtree_transaction.hpp#L22)

Configure navigation, semantics and drag against draft handles only.

<a name="classatlas_1_1ui_1_1subtree__transaction_1acb4197e19499cea30547ec1337cf25ec"></a>

### `staged`

```cpp
element_handle atlas::ui::subtree_transaction::staged(element_handle live) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/subtree_transaction.hpp#L23)

Translate a retained live handle.

<a name="classatlas_1_1ui_1_1subtree__transaction_1abf9220fa78c1d8feb344d4b2b85b2c3a"></a>

### `published`

```cpp
element_handle atlas::ui::subtree_transaction::published(element_handle draft) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/subtree_transaction.hpp#L24)

Translate a future live handle.

<a name="classatlas_1_1ui_1_1subtree__transaction_1a12e0238c2df2e270e205216b1eaa151e"></a>

### `order_children`

```cpp
void atlas::ui::subtree_transaction::order_children(element_handle parent, std::span< const element_handle > children)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/subtree_transaction.hpp#L25)

Complete draft permutation.

<a name="classatlas_1_1ui_1_1subtree__transaction_1ae52e05c8033700279c849be5bbcf1124"></a>

### `bind`

```cpp
void atlas::ui::subtree_transaction::bind(element_handle draft, std::shared_ptr< input_handler > handler, interaction_options options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/subtree_transaction.hpp#L27)

Stage a handler for a draft element.

<a name="classatlas_1_1ui_1_1subtree__transaction_1a0b3927a1d1adbab5b6205ec5ebb10bf2"></a>

### `retire`

```cpp
void atlas::ui::subtree_transaction::retire(element_handle live)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/subtree_transaction.hpp#L29)

Defer old-generation lifecycle cleanup normally.

<a name="classatlas_1_1ui_1_1subtree__transaction_1a7a6dc6cc2cb52b0ef6fef1e597e7b10b"></a>

### `manage_scroll_anchor`

```cpp
void atlas::ui::subtree_transaction::manage_scroll_anchor(element_handle draft)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/subtree_transaction.hpp#L30)

Logical source owns scroll compensation.

<a name="classatlas_1_1ui_1_1subtree__transaction_1a77b3c07eac361e693276ee6afdef736c"></a>

### `commit`

```cpp
void atlas::ui::subtree_transaction::commit()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/ui/include/atlas/ui/subtree_transaction.hpp#L31)

Publish both candidates without allocation or user callbacks.

