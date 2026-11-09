# atlas::jobs::job_label

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/jobs/include/atlas/jobs/job_trace.hpp#L21)

Owned task name/category; categories describe observations and do not select priority.

## Public Attrib

<a name="structatlas_1_1jobs_1_1job__label_1a10d7e44dc0080e471ff166f91129d70d"></a>

### `name`

```cpp
std::string atlas::jobs::job_label::name
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/jobs/include/atlas/jobs/job_trace.hpp#L42)

Owned diagnostic task name, copied from temporary caller labels.

<a name="structatlas_1_1jobs_1_1job__label_1a1d98962f1dd16d668be7a14d34f7a82e"></a>

### `category`

```cpp
std::string atlas::jobs::job_label::category
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/jobs/include/atlas/jobs/job_trace.hpp#L44)

Owned diagnostic category; an empty child category inherits from its parent.

## Public Func

<a name="structatlas_1_1jobs_1_1job__label_1a5fdcdb25d52f2edd8577bc2daa8266e6"></a>

### `job_label`

```cpp
atlas::jobs::job_label::job_label(std::string value, std::string group={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/jobs/include/atlas/jobs/job_trace.hpp#L28)

Initialize owned task name/category; categories describe observations and do not select priority.

- **value**: Owned task name.

- **group**: Optional diagnostic category.

<a name="structatlas_1_1jobs_1_1job__label_1aa8a7ab86a2fc1fe9581c75c04952d641"></a>

### `job_label`

```cpp
atlas::jobs::job_label::job_label(const char *value)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/jobs/include/atlas/jobs/job_trace.hpp#L37)

Initialize owned task name/category; categories describe observations and do not select priority.

- **value**: Task name copied into owned storage; null produces an empty name.

