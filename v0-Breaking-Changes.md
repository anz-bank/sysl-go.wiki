A description of breaking changes introduced in `v0` of `sysl-go` and their remediation measures.

## v0.1.0 - Build metadata
https://github.com/anz-bank/sysl-go/releases/tag/v0.1.0 - [4e7e986](https://github.com/anz-bank/sysl-go/tree/4e7e9869973d3b8a875ef314c1ffb32cf34d6847)

Introduces build metadata within sysl-go.

#### Remediation

1. Remove metadata parameter from core.Server

```go
// old
core.Server(ctx, name, handler, grpc, logger, registry, buildMetadata)

// new
core.Server(ctx, name, handler, grpc, logger, registry)
```

2. Move build flags to core namespace

```makefile
# old
go build -ldflags="-X main.Name=foo"

# new
go build -ldflags "-X github.com/anz-bank/sysl-go/core.Name=foo"
```