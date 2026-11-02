# atlas::jobs::job_diagnostic

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/c6a838579bc8c324c6244569709a9af35c1ca65a/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L86)

One bounded declared-access finding with both participating task labels.

## Public Attrib

<a name="structatlas_1_1jobs_1_1job__diagnostic_1ac2674653a1e7a68a11e51e90c637ec33"></a>

### `kind`

```cpp
diagnostic_kind atlas::jobs::job_diagnostic::kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c6a838579bc8c324c6244569709a9af35c1ca65a/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L89)

Conflict, escaped guard or advisory false-sharing classification.

<a name="structatlas_1_1jobs_1_1job__diagnostic_1aa1e35202fe697205a074fae7576b71c6"></a>

### `severity`

```cpp
diagnostic_severity atlas::jobs::job_diagnostic::severity
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c6a838579bc8c324c6244569709a9af35c1ca65a/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L91)

Whether the finding is a contract error or an advisory warning.

<a name="structatlas_1_1jobs_1_1job__diagnostic_1a1102ce3e1ba54230312a95ab89b132e0"></a>

### `job_name`

```cpp
std::string atlas::jobs::job_diagnostic::job_name
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c6a838579bc8c324c6244569709a9af35c1ca65a/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L93)

Owned diagnostic label of the task reporting this finding.

<a name="structatlas_1_1jobs_1_1job__diagnostic_1a87a5191d69182ea6556b023bc72e0a15"></a>

### `other_job_name`

```cpp
std::string atlas::jobs::job_diagnostic::other_job_name
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c6a838579bc8c324c6244569709a9af35c1ca65a/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L95)

Diagnostic label of the other task participating in the access finding.

