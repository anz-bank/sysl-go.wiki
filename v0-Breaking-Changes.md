A description of breaking changes introduced in `v0` of `sysl-go` and their remediation measures.

## v0.1.0 - Build metadata
https://github.com/anz-bank/sysl-go/releases/tag/v0.1.0 - [4e7e986](https://github.com/anz-bank/sysl-go/tree/4e7e9869973d3b8a875ef314c1ffb32cf34d6847)

Introduces build metadata within `sysl-go`.

#### Remediation

1. Remove metadata parameter from `core.Server`

```go
// old
core.Server(ctx, name, handler, grpc, logger, registry, buildMetadata)

// new
core.Server(ctx, name, handler, grpc, logger, registry)
```

2. Move build flags to `core` namespace

```makefile
# old
go build -ldflags="-X main.Name=foo"

# new
go build -ldflags "-X github.com/anz-bank/sysl-go/core.Name=foo"
```

## v0.5.0 - Error mapping
https://github.com/anz-bank/sysl-go/releases/tag/v0.5.0 - [d749e18](https://github.com/anz-bank/sysl-go/commit/d749e18a3b6328511e3cba5f5c10d935fc2d8e97)

This change does the following:
1. Introduce error types defined in `sysl`
2. Change the interaction between the framework and custom code to support internal error handling.

#### Remediation

1. Upgrade `sysl` to `v0.42.0` or above.

2. Change `RestGenCallback` `HandleError` to `MapError`

```go
// old
// HandleError allows custom HTTP errors to be added to `sys-go` errors
HandleError(ctx context.Context, w http.ResponseWriter, kind common.Kind, message string, cause error)

// new
// MapError maps an error to an HTTPError in instances where custom error mapping is 
// required. Return nil to perform default error mapping; defined as: 
// 1. CustomError.HTTPError if the original error is a CustomError, otherwise
// 2. common.MapError
MapError(ctx context.Context, err error) *common.HTTPError
```

Please note that the `err` passed through is currently guaranteed to be a `ServerError` however this is subject to change.

3. Replace custom error handling with `sysl` errors (optional)

```text
!type BusinessLogicError [~error]:
    http_status <: string [value = "500"]
    http_code <: string [value = "1001"]
    http_message <: string [value = "Business logic error"]
```

Errors defined in `sysl` can be used an as `error` and will automatically be mapped to an appropriate `HTTPError` if `nil` is returned from `MapError`.