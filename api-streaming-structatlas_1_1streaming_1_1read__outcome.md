# atlas::streaming::read_outcome

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/streaming/include/atlas/streaming/read_ticket.hpp#L38)

Bounded ticket snapshot. A delivered read may carry an acquisition error.

## Public Attrib

<a name="structatlas_1_1streaming_1_1read__outcome_1a68a2bebed5e0dee8de9a9248e786b229"></a>

### `delivery`

```cpp
delivery_status atlas::streaming::read_outcome::delivery {delivery_status::invalid_ticket}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/streaming/include/atlas/streaming/read_ticket.hpp#L40)

Independent delivery status.

<a name="structatlas_1_1streaming_1_1read__outcome_1a4544b7bd3864ec880432dab9fac906da"></a>

### `failure`

```cpp
std::optional<read_errc> atlas::streaming::read_outcome::failure {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/streaming/include/atlas/streaming/read_ticket.hpp#L41)

Acquisition error, if known.

<a name="structatlas_1_1streaming_1_1read__outcome_1a434b09da5b80d1667d9bad202a7b56a0"></a>

### `delivery_error`

```cpp
std::optional<jobs::job_failure> atlas::streaming::read_outcome::delivery_error {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/streaming/include/atlas/streaming/read_ticket.hpp#L42)

Callback or dispatch cause.

## Public Func

<a name="structatlas_1_1streaming_1_1read__outcome_1a08c68780182c059496bd42c96ee4e8b1"></a>

### `delivered`

```cpp
bool atlas::streaming::read_outcome::delivered() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/streaming/include/atlas/streaming/read_ticket.hpp#L45)

True when the consumer completed normally, including on acquisition failure.

