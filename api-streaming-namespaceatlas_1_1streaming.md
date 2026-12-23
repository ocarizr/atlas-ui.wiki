# atlas::streaming

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L27)



- [atlas::streaming::asset_metadata](api-streaming-structatlas_1_1streaming_1_1asset__metadata)

- [atlas::streaming::asset_route](api-streaming-structatlas_1_1streaming_1_1asset__route)

- [atlas::streaming::asset_streamer](api-streaming-classatlas_1_1streaming_1_1asset__streamer)

- [atlas::streaming::bundle_mount](api-streaming-structatlas_1_1streaming_1_1bundle__mount)

- [atlas::streaming::catalog_streamer](api-streaming-classatlas_1_1streaming_1_1catalog__streamer)

- [atlas::streaming::completion_callback](api-streaming-classatlas_1_1streaming_1_1completion__callback)

- [atlas::streaming::file_snapshot](api-streaming-classatlas_1_1streaming_1_1file__snapshot)

- [atlas::streaming::full_read_request](api-streaming-structatlas_1_1streaming_1_1full__read__request)

- [atlas::streaming::loose_file_asset](api-streaming-structatlas_1_1streaming_1_1loose__file__asset)

- [atlas::streaming::memory_asset](api-streaming-structatlas_1_1streaming_1_1memory__asset)

- [atlas::streaming::read_failure](api-streaming-classatlas_1_1streaming_1_1read__failure)

- [atlas::streaming::read_options](api-streaming-structatlas_1_1streaming_1_1read__options)

- [atlas::streaming::read_outcome](api-streaming-structatlas_1_1streaming_1_1read__outcome)

- [atlas::streaming::read_request](api-streaming-structatlas_1_1streaming_1_1read__request)

- [atlas::streaming::read_stamp](api-streaming-structatlas_1_1streaming_1_1read__stamp)

- [atlas::streaming::read_ticket](api-streaming-classatlas_1_1streaming_1_1read__ticket)

- [atlas::streaming::source_changed](api-streaming-classatlas_1_1streaming_1_1source__changed)

- [atlas::streaming::source_root](api-streaming-structatlas_1_1streaming_1_1source__root)

- [atlas::streaming::storage_mount](api-streaming-structatlas_1_1streaming_1_1storage__mount)

- [atlas::streaming::streamer_limits](api-streaming-structatlas_1_1streaming_1_1streamer__limits)

- [atlas::streaming::streamer_statistics](api-streaming-structatlas_1_1streaming_1_1streamer__statistics)

- [atlas::streaming::typed_read_request](api-streaming-structatlas_1_1streaming_1_1typed__read__request)

## Enum

<a name="bootstrap_8hpp_1a1b9cffbbd58702acd97c0e25855f24d5"></a>

### `storage_errc`

```cpp
storage_errc
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/streaming/include/atlas/streaming/bootstrap.hpp#L21)

Storage errors reported before parsing any application metadata.

<a name="bootstrap_8hpp_1a1b9cffbbd58702acd97c0e25855f24d5aa9607257980de2468d8c9c234316ecf4"></a>

#### `wrong_thread`

Blocking storage is forbidden in a job or observer.

<a name="bootstrap_8hpp_1a1b9cffbbd58702acd97c0e25855f24d5a24e25d0f9d1a614fbf1819cec9b44901"></a>

#### `invalid_limit`

The requested cap is outside the bootstrap budget.

<a name="bootstrap_8hpp_1a1b9cffbbd58702acd97c0e25855f24d5aea21841da70e6405af19fabc4ff8bdd9"></a>

#### `missing`

The selected path does not exist.

<a name="bootstrap_8hpp_1a1b9cffbbd58702acd97c0e25855f24d5ab73e261bfaa1c0ffd9ea0e0139750aeb"></a>

#### `not_regular`

A directory, link or special file cannot be a descriptor.

<a name="bootstrap_8hpp_1a1b9cffbbd58702acd97c0e25855f24d5aa2e4822a98337283e39f7b60acf85ec9"></a>

#### `empty`

Existing metadata must contain at least one byte.

<a name="bootstrap_8hpp_1a1b9cffbbd58702acd97c0e25855f24d5a7a45a1d1bfe36a2c1205fbd1b450d80a"></a>

#### `too_large`

The file exceeded the caller's limit.

<a name="bootstrap_8hpp_1a1b9cffbbd58702acd97c0e25855f24d5a38881e0a24039dc2621e1d6f86cb71f7"></a>

#### `cancelled`

Export stopped before opening its destination.

<a name="bootstrap_8hpp_1a1b9cffbbd58702acd97c0e25855f24d5acccc32f2a5f7dc7b87d2f85daea66789"></a>

#### `io_error`

A filesystem operation failed.

<a name="read__ticket_8hpp_1a24104f5b68822db3fddaebfc42b1c4fd"></a>

### `read_errc`

```cpp
read_errc
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/streaming/include/atlas/streaming/read_ticket.hpp#L15)

Acquisition failures, independent of whether the consumer accepted the result.

<a name="read__ticket_8hpp_1a24104f5b68822db3fddaebfc42b1c4fda38881e0a24039dc2621e1d6f86cb71f7"></a>

#### `cancelled`

Cooperative stop observed before delivery began.

<a name="read__ticket_8hpp_1a24104f5b68822db3fddaebfc42b1c4fda3bbd972459b6231d5af8af7aa26e5fb8"></a>

#### `source_changed`

A registered generation changed.

<a name="read__ticket_8hpp_1a24104f5b68822db3fddaebfc42b1c4fda7500611bf7030bc99d25c354e7b64714"></a>

#### `not_found`

No registered asset for the requested key.

<a name="read__ticket_8hpp_1a24104f5b68822db3fddaebfc42b1c4fda4fb901c70a0fdc05b55d95985f3300b0"></a>

#### `out_of_range`

Exact range exceeds the source.

<a name="read__ticket_8hpp_1a24104f5b68822db3fddaebfc42b1c4fdaf066046fed1ddb2a6d6eb43e445b50a6"></a>

#### `invalid_data`

Missing backing bytes or damaged bundle data.

<a name="read__ticket_8hpp_1a24104f5b68822db3fddaebfc42b1c4fdacccc32f2a5f7dc7b87d2f85daea66789"></a>

#### `io_error`

Failure opening or reading storage.

<a name="read__ticket_8hpp_1a24104f5b68822db3fddaebfc42b1c4fda5ea42cc8dbd653d9afd96c1d2fd147e2"></a>

#### `out_of_memory`

Output allocation failed.

<a name="read__ticket_8hpp_1a24104f5b68822db3fddaebfc42b1c4fdab7d48952407b207a3ac43119390ca8d2"></a>

#### `capacity_exceeded`

Memory copy children could not be admitted.

<a name="read__ticket_8hpp_1a24104f5b68822db3fddaebfc42b1c4fda3d9fd48f8a61d2ef1bcabffb3e2c2336"></a>

#### `internal_error`

Unexpected copy failure.

<a name="read__ticket_8hpp_1af286d91dc1618e1cf84f2be121a0903d"></a>

### `delivery_status`

```cpp
delivery_status
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/streaming/include/atlas/streaming/read_ticket.hpp#L29)

Terminal state of the accepted delivery.

<a name="read__ticket_8hpp_1af286d91dc1618e1cf84f2be121a0903da0e3a8d38d6a037ceca6885c6b654124e"></a>

#### `delivered`

The consumer handled bytes or an acquisition error.

<a name="read__ticket_8hpp_1af286d91dc1618e1cf84f2be121a0903da6f1c0a920d06d059ab538f86fd5935e3"></a>

#### `callback_failed`

The consumer reported a failure or threw.

<a name="read__ticket_8hpp_1af286d91dc1618e1cf84f2be121a0903dacea2f40f12d6652a01879e468e67a45a"></a>

#### `dispatch_rejected`

No CPU delivery could be scheduled.

<a name="read__ticket_8hpp_1af286d91dc1618e1cf84f2be121a0903da1d3366d97761fe2013c17bf3364a78e1"></a>

#### `invalid_ticket`

No accepted read is associated with this handle.

## Typedef

<a name="asset__streamer_8hpp_1a7a57f2c74e45f693dfe567e35aef9581"></a>

### `asset_bytes`

```cpp
using atlas::streaming::asset_bytes = std::pmr::vector<std::uint8_t>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L30)

Owned contiguous bytes delivered immutably by the streamer.

<a name="asset__streamer_8hpp_1ab6600bd19d487f7951171ac0c1c1d511"></a>

### `asset_source`

```cpp
using atlas::streaming::asset_source = std::variant<memory_asset, loose_file_asset, file_snapshot>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L92)

Registered memory, live path or captured file generation.

<a name="asset__streamer_8hpp_1a05fbc979db7154e714c2aea48c37dc5c"></a>

### `asset_catalog`

```cpp
using atlas::streaming::asset_catalog = std::unordered_map<std::string, asset_source>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L94)

Immutable logical asset-ID to registered source mapping.

<a name="asset__streamer_8hpp_1ad2ccd2eab6d1788804be3c7351afbc2d"></a>

### `read_result`

```cpp
using atlas::streaming::read_result = std::variant<std::shared_ptr<const asset_bytes>, read_failure>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L198)

Owned immutable exact bytes or the acquisition failure.

<a name="asset__streamer_8hpp_1a485f47adef33c216492a7b06cc1fc64b"></a>

### `read_completion`

```cpp
using atlas::streaming::read_completion = completion_callback<read_result>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L200)

Ready-result callback executed as CPU work; it must not block on another read.

<a name="catalog__streamer_8hpp_1aa58957fdcf8d084d38585d397fea2daf"></a>

### `typed_read_completion`

```cpp
using atlas::streaming::typed_read_completion = completion_callback<read_stamp, read_result>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L95)

Ready callback owns its result and carries the generation to the publication owner.

## Func

<a name="bootstrap_8hpp_1aa40318e253f6e7be257097916e651061"></a>

### `read_bootstrap`

```cpp
result< std::string, storage_errc > atlas::streaming::read_bootstrap(const std::filesystem::path &path, std::size_t limit)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/streaming/include/atlas/streaming/bootstrap.hpp#L35)

Read a pre-authorized descriptor before a mount exists, capped at 64 KiB.

The composition root owns path authorization and optional-file policy.

<a name="bootstrap_8hpp_1a01b9972bf11c866b09aae1fe494ad1e8"></a>

### `read_for_setup`

```cpp
std::shared_ptr< const asset_bytes > atlas::streaming::read_for_setup(asset_streamer &storage, read_request request)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/streaming/include/atlas/streaming/bootstrap.hpp#L40)

Join a registered read during setup, before any consumer can borrow a worker stack.

Retain the charged bytes on success. Propagate legacy errors on the coordinator.

<a name="bootstrap_8hpp_1a4fd504e7b7bc795738beb319f0fcc51b"></a>

### `export_profile`

```cpp
result< void, storage_errc > atlas::streaming::export_profile(const std::filesystem::path &path, const diagnostics::profiler &profile, const std::stop_token &cancellation={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/streaming/include/atlas/streaming/bootstrap.hpp#L45)

Export one drained capture. Cancellation is honored until the destination is opened.

Success includes closing the stream. No durable flush or rotation is implied.

<a name="catalog__streamer_8hpp_1ada52333d7683967ebb003dfc04cb3b0e"></a>

### `prepare_loose_mount`

```cpp
storage_mount atlas::streaming::prepare_loose_mount(const assets::catalog &catalog, std::span< const source_root > roots, const diagnostics::services &sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L58)

Validate canonical containment and logical lengths before registering loose files.

