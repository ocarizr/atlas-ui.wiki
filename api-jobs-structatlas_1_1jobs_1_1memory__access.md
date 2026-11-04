# atlas::jobs::memory_access

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/dece52cc12db18a52dfd6487d45204c45d55d855/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L36)

Borrowed contiguous byte-region declaration; it neither pins memory nor performs accesses.

## Public Attrib

<a name="structatlas_1_1jobs_1_1memory__access_1a0f6f44e8c2ad2dc3dcb0e24384dbd0e7"></a>

### `data`

```cpp
const void* atlas::jobs::memory_access::data
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dece52cc12db18a52dfd6487d45204c45d55d855/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L39)

Borrowed start address; acquiring a guard does not own or pin the pointed-to memory.

<a name="structatlas_1_1jobs_1_1memory__access_1aa0d0ddcbf6cd272e5fbe1742bc52919c"></a>

### `bytes`

```cpp
std::size_t atlas::jobs::memory_access::bytes
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dece52cc12db18a52dfd6487d45204c45d55d855/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L41)

Extent in bytes of this declared contiguous memory region.

<a name="structatlas_1_1jobs_1_1memory__access_1a356cbe0fb90e5569c713cd1a7f4d1fac"></a>

### `mode`

```cpp
access_mode atlas::jobs::memory_access::mode
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dece52cc12db18a52dfd6487d45204c45d55d855/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L43)

Declared read/write access intent for a byte range.

