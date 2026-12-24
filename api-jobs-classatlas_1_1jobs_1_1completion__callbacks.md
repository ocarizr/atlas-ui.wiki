# atlas::jobs::completion_callbacks

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L183)

Origin-thread notification registrar; source results and notification outcomes remain independent. Registration shares the pool's record budget and can throw [job_capacity_exceeded](api-jobs-classatlas_1_1jobs_1_1job__capacity__exceeded) even for terminal sources or nonmatching filters. Rejection releases listener input without changing source outcomes or existing listeners; registration never invokes the listener inline.

## Public Func

<a name="classatlas_1_1jobs_1_1completion__callbacks_1a4d0b9f9b210a65a2a7b5f7cd595a0655"></a>

### `on`

```cpp
template <detail::completion_function Function>
task_handle atlas::jobs::completion_callbacks::on(completion_event event, const task_handle &source, job_label label, Function function) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L193)

Register an origin-thread notification for the selected terminal outcome filter.

- **event**: Terminal outcome filter; notification failures never replace source outcomes.

- **source**: Completed-source handle belonging to the originating runtime/thread.

- **label**: Owned diagnostic name and optional category for this work.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1completion__callbacks_1afe17fba6b40c70ef3410e3d1254b8a1d"></a>

### `on`

```cpp
template <typename Data, typename Function>
task_handle atlas::jobs::completion_callbacks::on(completion_event event, const task_handle &source, job_label label, Data data, Function function) const
requires detail::completion_data_function<Function, Data>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L211)

Register an origin-thread notification for the selected terminal outcome filter.

- **event**: Terminal outcome filter; notification failures never replace source outcomes.

- **source**: Completed-source handle belonging to the originating runtime/thread.

- **label**: Owned diagnostic name and optional category for this work.

- **data**: Input value retained by the newly submitted task and its attached descendants; borrowed targets must independently remain valid through that task completion.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1completion__callbacks_1a8d4f585cef0bef83928ac70248240b73"></a>

### `on_complete`

```cpp
template <detail::completion_function Function>
task_handle atlas::jobs::completion_callbacks::on_complete(const task_handle &source, job_label label, Function function) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L227)

Register a notification for every terminal source result, including failure, cancellation and skips.

- **source**: Completed-source handle belonging to the originating runtime/thread.

- **label**: Owned diagnostic name and optional category for this work.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1completion__callbacks_1aa353ebe63a3decba65e0549c15dc6fe5"></a>

### `on_complete`

```cpp
template <typename Data, typename Function>
task_handle atlas::jobs::completion_callbacks::on_complete(const task_handle &source, job_label label, Data data, Function function) const
requires detail::completion_data_function<Function, Data>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L242)

Register a notification for every terminal source result, including failure, cancellation and skips.

- **source**: Completed-source handle belonging to the originating runtime/thread.

- **label**: Owned diagnostic name and optional category for this work.

- **data**: Input value retained by the newly submitted task and its attached descendants; borrowed targets must independently remain valid through that task completion.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1completion__callbacks_1a50fb9011be3fc67eec9c0cd07ebfe191"></a>

### `on_success`

```cpp
template <detail::completion_function Function>
task_handle atlas::jobs::completion_callbacks::on_success(const task_handle &source, job_label label, Function function) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L255)

Register a notification only for successful source completion.

- **source**: Completed-source handle belonging to the originating runtime/thread.

- **label**: Owned diagnostic name and optional category for this work.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1completion__callbacks_1a5d0596158c4efd680ae206b635a68e97"></a>

### `on_success`

```cpp
template <typename Data, typename Function>
task_handle atlas::jobs::completion_callbacks::on_success(const task_handle &source, job_label label, Data data, Function function) const
requires detail::completion_data_function<Function, Data>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L269)

Register a notification only for successful source completion.

- **source**: Completed-source handle belonging to the originating runtime/thread.

- **label**: Owned diagnostic name and optional category for this work.

- **data**: Input value retained by the newly submitted task and its attached descendants; borrowed targets must independently remain valid through that task completion.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1completion__callbacks_1a651de72dc0dcfb43707cfddec0cf7566"></a>

### `on_failure`

```cpp
template <detail::completion_function Function>
task_handle atlas::jobs::completion_callbacks::on_failure(const task_handle &source, job_label label, Function function) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L283)

Register a notification only for a failed source; notification failures remain separate.

- **source**: Completed-source handle belonging to the originating runtime/thread.

- **label**: Owned diagnostic name and optional category for this work.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1completion__callbacks_1a69d2de877ed7bd8efaeaab5d76f9fed1"></a>

### `on_failure`

```cpp
template <typename Data, typename Function>
task_handle atlas::jobs::completion_callbacks::on_failure(const task_handle &source, job_label label, Data data, Function function) const
requires detail::completion_data_function<Function, Data>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L298)

Register a notification only for a failed source; notification failures remain separate.

- **source**: Completed-source handle belonging to the originating runtime/thread.

- **label**: Owned diagnostic name and optional category for this work.

- **data**: Input value retained by the newly submitted task and its attached descendants; borrowed targets must independently remain valid through that task completion.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1completion__callbacks_1ae00f1d34aec254fbd6f2b54bded72e9d"></a>

### `on_cancelled`

```cpp
template <detail::completion_function Function>
task_handle atlas::jobs::completion_callbacks::on_cancelled(const task_handle &source, job_label label, Function function) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L311)

Register a notification only for cooperative cancellation of the source.

- **source**: Completed-source handle belonging to the originating runtime/thread.

- **label**: Owned diagnostic name and optional category for this work.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1completion__callbacks_1af43a0e68a199afbd2c18094c37ba2e34"></a>

### `on_cancelled`

```cpp
template <typename Data, typename Function>
task_handle atlas::jobs::completion_callbacks::on_cancelled(const task_handle &source, job_label label, Data data, Function function) const
requires detail::completion_data_function<Function, Data>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L325)

Register a notification only for cooperative cancellation of the source.

- **source**: Completed-source handle belonging to the originating runtime/thread.

- **label**: Owned diagnostic name and optional category for this work.

- **data**: Input value retained by the newly submitted task and its attached descendants; borrowed targets must independently remain valid through that task completion.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1completion__callbacks_1abc6e967a4ff02b83211bfc69b05e9b54"></a>

### `on_skipped`

```cpp
template <detail::completion_function Function>
task_handle atlas::jobs::completion_callbacks::on_skipped(const task_handle &source, job_label label, Function function) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L339)

Register a notification only when a failed/cancelled prerequisite suppressed the source body.

- **source**: Completed-source handle belonging to the originating runtime/thread.

- **label**: Owned diagnostic name and optional category for this work.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1completion__callbacks_1a389c4c64a12ac08227322ef79b8fcc6b"></a>

### `on_skipped`

```cpp
template <typename Data, typename Function>
task_handle atlas::jobs::completion_callbacks::on_skipped(const task_handle &source, job_label label, Data data, Function function) const
requires detail::completion_data_function<Function, Data>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L354)

Register a notification only when a failed/cancelled prerequisite suppressed the source body.

- **source**: Completed-source handle belonging to the originating runtime/thread.

- **label**: Owned diagnostic name and optional category for this work.

- **data**: Input value retained by the newly submitted task and its attached descendants; borrowed targets must independently remain valid through that task completion.

- **function**: Capture-free callback invoked with an executor-created context.

