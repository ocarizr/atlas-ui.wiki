# atlas::ui_content::link_error

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/ui_content/include/atlas/ui_content/link_validation.hpp#L29)

A stable first failure, independent of candidate lifetime.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1link__error_1ab7e38256b5e60aa94a6560221aaa4eb3"></a>

### `code`

```cpp
link_errc atlas::ui_content::link_error::code
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/ui_content/include/atlas/ui_content/link_validation.hpp#L31)

Reason for rejection.

<a name="structatlas_1_1ui__content_1_1link__error_1a1243dc4ef060f49f4388e15118666852"></a>

### `id`

```cpp
std::string atlas::ui_content::link_error::id
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/ui_content/include/atlas/ui_content/link_validation.hpp#L32)

Declaration ID, bounded to 64 bytes. Empty for document limits.

<a name="structatlas_1_1ui__content_1_1link__error_1a1c9f8b1fd028564ddd4763ddc35d2b80"></a>

### `field`

```cpp
std::string_view atlas::ui_content::link_error::field
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/ui_content/include/atlas/ui_content/link_validation.hpp#L33)

Static field name within the declaration.

<a name="structatlas_1_1ui__content_1_1link__error_1a30cade50634010cf1b8347bd2359bcbc"></a>

### `index`

```cpp
std::size_t atlas::ui_content::link_error::index
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/ui_content/include/atlas/ui_content/link_validation.hpp#L34)

Zero-based declaration position within its collection.

