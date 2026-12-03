# Sources for `skills/algorithmic-intelligence/references/languages/GO.md`

Where each claim in that file comes from, for maintainers and reviewers. Not part of the installed skill. Standard library pages are at pkg.go.dev/<package> (for example pkg.go.dev/slices#Delete); the language specification is go.dev/ref/spec; release notes are go.dev/doc/go1.NN. Runtime source paths are in github.com/golang/go.

## Version and platform

- The `go` line selecting language semantics, and the `toolchain` line: go.dev/doc/modules/gomod-ref ("go", "toolchain") and go.dev/doc/toolchain.
- `int` is 32 or 64 bits: go.dev/ref/spec#Numeric_types ("implementation-specific sizes").

## Built-in structures

- Slices sharing the underlying array, `append`, and capacity: go.dev/ref/spec#Slice_types, #Slice_expressions, #Appending_and_copying_slices. The growth factor is not specified; it is in `runtime/slice.go` (`growslice`) and has changed between releases.
- `slices` package (1.21): go.dev/doc/go1.21 ("New slices package"); `slices.Delete` zeroing the vacated elements: go.dev/doc/go1.22 ("slices") and pkg.go.dev/slices#Delete.
- `slices.Sort` and `SortFunc` not guaranteed stable, `SortStableFunc` stable: pkg.go.dev/slices#Sort, #SortFunc, #SortStableFunc.
- `slices.BinarySearch` returning the earliest position: pkg.go.dev/slices#BinarySearch.
- `slices.Compact` replacing consecutive runs: pkg.go.dev/slices#Compact.
- `sort.Slice` not stable, `sort.SliceStable` stable, `sort.Search` smallest index: pkg.go.dev/sort#Slice, #SliceStable, #Search.
- Map iteration order unspecified: go.dev/ref/spec#For_statements ("The iteration order over maps is not specified and is not guaranteed to be the same from one iteration to the next"). Randomized start: `runtime` map iteration (implementation behavior).
- Concurrent map writes detected as a fatal error: go.dev/doc/faq#atomic_maps and go.dev/doc/go1.6 ("Runtime": best-effort detection of concurrent misuse of maps); a fatal error is not a panic and cannot be recovered (`runtime.fatal`, implementation behavior).
- `maps.Keys` returning `iter.Seq` (1.23): pkg.go.dev/maps#Keys and go.dev/doc/go1.23 ("Iterators"); `slices.Sorted`: pkg.go.dev/slices#Sorted. `clear` (1.21): go.dev/ref/spec#Clear.
- `container/heap` costs and `Fix`: pkg.go.dev/container/heap (each function's documentation gives its complexity).
- `strings.Builder.Grow`: pkg.go.dev/strings#Builder.Grow.
- `unique.Make` and handle comparison (1.23): pkg.go.dev/unique.
- `sync.Map`'s two documented use cases: pkg.go.dev/sync#Map.
- `sync.OnceValue` (1.21): pkg.go.dev/sync#OnceValue.

## Packages

- golang.org/x/sync (Go project): pkg.go.dev/golang.org/x/sync/errgroup (`SetLimit`, `WithContext` cancelling on first error), pkg.go.dev/golang.org/x/sync/singleflight (shared results), pkg.go.dev/golang.org/x/sync/semaphore.
- github.com/google/btree was considered and left out: its repository is archived (last release v1.1.3, 2024-08-21).
- github.com/bits-and-blooms/bitset: pkg.go.dev/github.com/bits-and-blooms/bitset (BSD-3-Clause; grows to the largest index set). Latest release v1.30.0 (2026-11-19).
- golang.org/x/sync: BSD-3-Clause, v0.25.0 (2026-10-15).
- Publisher, license, and latest release for each: the module's page on pkg.go.dev ("Licenses", "Versions"). Recheck maintenance before relying on a package.

## Hidden costs

- String concatenation creating a new string: go.dev/ref/spec#String_concatenation; `strings.Builder` minimizing copying: pkg.go.dev/strings#Builder.
- Conversions between strings and byte or rune slices copying: go.dev/ref/spec#Conversions_to_and_from_a_string_type. The compiler's no-copy cases (map index with `string(b)`, comparisons) are implementation behavior: `cmd/compile` (`walk/convert.go`).
- `strings.Clone` (1.20) for keeping a small part of a large string: pkg.go.dev/strings#Clone; `slices.Clone`: pkg.go.dev/slices#Clone.
- Range loops copying each element into the iteration variable: go.dev/ref/spec#For_range.
- `regexp.MustCompile` intended for package-level variables: pkg.go.dev/regexp#MustCompile.
- Interface conversion and allocation: go.dev/doc/effective_go#interfaces (conversion semantics); the allocation is escape-analysis behavior, visible with `-gcflags=-m`.
- `defer` running at function return: go.dev/ref/spec#Defer_statements.
- `*os.File` writes going directly to the file descriptor (no buffering): pkg.go.dev/os#File.Write; `bufio`: pkg.go.dev/bufio.
- `bufio.Scanner` default `MaxScanTokenSize` of 64 KiB and `ErrTooLong`: pkg.go.dev/bufio#pkg-constants and #Scanner.Buffer.
- Timers collectable before they fire when the main module's `go` line is 1.23 or later: go.dev/doc/go1.23#timer-changes.
- Maps not shrinking after deletes, Swiss-table maps (1.24+) included: github.com/golang/go/issues/20135, open as of 2026-12 (implementation behavior; recheck, a shrinking change was proposed in 2026-11).

## Input handling and security

- `strconv.Atoi`, `ParseInt` (sign, base 0 prefixes and underscores, `ErrRange`), `ParseFloat` (`NaN`, `Inf`, `Infinity`, hexadecimal, underscores per the Go literal syntax): pkg.go.dev/strconv#ParseInt and #ParseFloat. Underscores in `ParseFloat` without a prefix: measured (`"1_000"` gives 1000) on Go 1.27.4, 2026-12; the documentation says only "as defined by the Go syntax for floating-point literals".
- `unicode.IsDigit` covering Unicode decimal digits: pkg.go.dev/unicode#IsDigit.
- Non-constant float-to-integer conversions out of range being implementation-dependent, integer conversions truncating: go.dev/ref/spec#Conversions_between_numeric_types.
- `regexp` guaranteeing linear time, RE2 syntax, no backreferences: pkg.go.dev/regexp (package overview) and github.com/google/re2/wiki/Syntax; the 1000 repetition limit: pkg.go.dev/regexp/syntax (`ErrInvalidRepeatSize`).
- Per-map hash seeds: `runtime` map implementation (`internal/runtime/maps` from 1.24; implementation behavior).
- Maximum goroutine stack and the fatal error: pkg.go.dev/runtime/debug#SetMaxStack.
- `encoding/json` nesting limit: `encoding/json/scanner.go` (`maxNestingDepth = 10000`, implementation behavior); go.dev/doc/go1.15#encoding/json mentions the limit without the number.
- `strings.ToUpper` rune-by-rune mapping: pkg.go.dev/strings#ToUpper; `EqualFold`: pkg.go.dev/strings#EqualFold.
- `go test` running `TestMain` and `init`: pkg.go.dev/testing ("Main"); `go generate`: go.dev/blog/generate and `go help generate`; cgo flags and the allowlist: pkg.go.dev/cmd/cgo; `GOTOOLCHAIN` downloads: go.dev/doc/toolchain; `GOPROXY=off` and `-mod=vendor`: go.dev/ref/mod#module-proxy and #vendoring.

## Bit manipulation

- `&^`, shifts arithmetic for signed and logical for unsigned, shift counts at least the width, negative counts panicking: go.dev/ref/spec#Arithmetic_operators ("Integer operators", "shift").
- Integer overflow wrapping: go.dev/ref/spec#Integer_overflow.
- `math/bits` functions, `TrailingZeros64(0)` returning 64, `RotateLeft` with negative counts: pkg.go.dev/math/bits.

## Go-specific traps

- `encoding/json` encoding nil slices as `null`: pkg.go.dev/encoding/json#Marshal ("a nil slice encodes as the null JSON value"). `reflect.DeepEqual` distinguishing nil and empty slices: pkg.go.dev/reflect#DeepEqual.
- Full slice expressions limiting capacity: go.dev/ref/spec#Slice_expressions ("Full slice expressions").
- Per-iteration loop variables from Go 1.22, gated on the `go` line: go.dev/doc/go1.22 ("Changes to the language") and go.dev/blog/loopvar-preview.
- Interfaces holding nil pointers: go.dev/doc/faq#nil_error.
- NaN map keys: go.dev/blog/maps and go.dev/ref/spec#Clear (clearing NaN entries).
- Unrecovered panics in a goroutine terminating the program: go.dev/ref/spec#Handling_panics.
- Integer division truncating and `%` sign: go.dev/ref/spec#Arithmetic_operators ("Integer operators").
- `time.Time` with `==` versus `Equal`, monotonic readings: pkg.go.dev/time ("Monotonic Clocks") and #Time.Equal.
- `sync.Pool` items removed without notification: pkg.go.dev/sync#Pool.
- `-gcflags=-m`: go.dev/doc/diagnostics and `go tool compile -help`.

## Testing and benchmarking

- Unexported identifiers visible to tests in the same package, `export_test.go`: pkg.go.dev/cmd/go ("Test packages"; `go help test`).
- Native fuzzing (1.18): go.dev/doc/security/fuzz. `math/rand/v2` (1.22): pkg.go.dev/math/rand/v2. rapid: pkg.go.dev/pgregory.net/rapid.
- Race detector: go.dev/doc/articles/race_detector. `testing/synctest`: pkg.go.dev/testing/synctest and go.dev/doc/go1.25 ("New testing/synctest package"; experimental in 1.24).
- `testing.B.Loop` (1.24): pkg.go.dev/testing#B.Loop and go.dev/doc/go1.24. `-benchmem`, `-count`: pkg.go.dev/cmd/go ("Testing flags"). benchstat: pkg.go.dev/golang.org/x/perf/cmd/benchstat.
- Profiling flags and pprof: go.dev/doc/diagnostics; `runtime/trace`: pkg.go.dev/runtime/trace; `net/http/pprof` registering handlers on the default mux: pkg.go.dev/net/http/pprof.
- Gobra: www.pm.inf.ethz.ch/research/gobra.html and github.com/viperproject/gobra.
- `crypto/subtle.ConstantTimeCompare` (returns immediately on differing lengths): pkg.go.dev/crypto/subtle#ConstantTimeCompare; `hmac.Equal`: pkg.go.dev/crypto/hmac#Equal.
