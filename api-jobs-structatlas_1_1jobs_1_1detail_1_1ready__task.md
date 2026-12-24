# atlas::jobs::detail::ready_task

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L56)

One ready child prepared by the built-in range adapter, without prerequisites.

## Public Attrib

<a name="structatlas_1_1jobs_1_1detail_1_1ready__task_1af3c1cb999af890464ee05977391d72ef"></a>

### `label`

```cpp
job_label atlas::jobs::detail::ready_task::label {""}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L58)

Child owns its diagnostic name and category through observation.

<a name="structatlas_1_1jobs_1_1detail_1_1ready__task_1a21a121b2bd655a497689183fc3f51130"></a>

### `body`

```cpp
task_body atlas::jobs::detail::ready_task::body
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L59)

Bound input prepared outside scheduler publication locks.

