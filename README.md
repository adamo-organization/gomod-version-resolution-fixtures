# GoMod VersionResolution Fixtures

Acceptance-test fixtures for [LIM-41032](https://apiiro.atlassian.net/browse/LIM-41032) (PR [apiiro/lim#45111](https://github.com/apiiro/lim/pull/45111)) — classifying `VersionResolution` for Go (GoMod) dependencies in the LIM SCA pipeline.

Each subdirectory is an independent Go module covering a distinct case the change touches. Point a scan at this repo and verify the resulting `DependencyGraphNode`s carry the `VersionResolution` / `VersionResolutionReference` values described below.

## Expected classification

| Path | Dep producer | `VersionResolution` | `VersionResolutionReference` |
|------|--------------|---------------------|-------------------------------|
| Analyzer — every node from `go mod graph` / `go list -m -mod=readonly all` | LIM `GoModManifestAnalyzer` | `Dynamic` | `null` |
| Collector — direct deps from static `go.mod` parse | LIM `GoModManifestCollector` (`StaticVersionResolution => Manifest`) | `Manifest` | `<path>/go.mod` |
| Unresolved (`IsUnresolvedDependency`) or empty `PackageVersion` | either | `Unknown` (skipped by `AnalyzersUtils.StampVersionResolution`) | `null` |

After `ManifestCollectorBase.MergeDependencies`, dynamic-set values win for nodes that appear in both: direct deps end up `Dynamic` (analyzer-stamped), transitives stay `Dynamic` (only the analyzer produces them).

## Cases

### `basic/`
Single direct dep (`github.com/google/uuid v1.6.0`), no transitives. `go.mod` + `go.sum` committed.
- **Expected**: one node (`uuid`), classified `Dynamic` + null reference from the analyzer.

### `with-indirect/`
Direct dep `github.com/sirupsen/logrus v1.9.3`, which pulls `golang.org/x/sys` as a `// indirect` entry. `go.mod` + `go.sum` committed.
- **Expected**: both `logrus` and `golang.org/x/sys` classified `Dynamic` + null reference. Verifies indirect deps are stamped the same as direct.

### `no-go-sum/`
Same content as `basic/` but **no `go.sum` committed**. Demonstrates that the absence of `go.sum` does not change the classification — the analyzer still runs the Go toolchain and stamps `Dynamic`. `go.sum` is checksum-only; it is **not** a `VersionResolutionReference` source.
- **Expected**: identical to `basic/` (one node, `Dynamic`, null reference). The Go toolchain will fetch checksums on the fly during analysis.

### `nested-modules/`
Two independent Go modules at different depths:
- `nested-modules/go.mod` (root) — requires `github.com/google/uuid`
- `nested-modules/service-a/go.mod` — requires `github.com/sirupsen/logrus`

Both have `go.sum`. The two modules are separate clusters in LIM's SCA flow.
- **Expected**: nodes from `nested-modules/go.mod` reference `nested-modules/go.mod` (via collector); nodes from `nested-modules/service-a/go.mod` reference `nested-modules/service-a/go.mod`. The analyzer-stamped `Dynamic` nodes have a `null` reference regardless of nesting depth.

## What is NOT covered

- **Unresolved / empty-version nodes**: valid Go modules require every `require` entry to have a pinned version, so this case is hard to produce in a real `go.mod`. It is exercised in the LIM unit tests (`GoModDependenciesAnalyzerTests`, `GoModManifestCollectorTests`) by feeding the helper synthetic nodes with `IsUnresolvedDependency = true` / `PackageVersion = ""`.
- **`LockFile` classification**: deliberately not produced for Go. `go.sum` is integrity-only; it does not back the resolved versions and is not used as a `VersionResolutionReference`. See the [PR description](https://github.com/apiiro/lim/pull/45111) for the rationale.
