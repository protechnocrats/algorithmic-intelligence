# Go

Record the Go version from the `go` line in `go.mod` (and any `toolchain` line), and the version the build and CI actually run; several functions and packages below were added in specific releases, and the `go` line also changes language semantics (loop variables, below). Record `GOOS`, `GOARCH`, and whether cgo is enabled: `int` is 32 or 64 bits by platform.

**Contents:** Built-in structures · Hidden costs · Bit manipulation · Go-specific traps · Testing and benchmarking

## Built-in structures

| Structure | API | Key costs | Notes |
|---|---|---|---|
| Slice | `[]T`, `append`, `make([]T, 0, n)` | index O(1), `append` amortized O(1), `s[i:j]` O(1) | A slice expression is a view sharing the backing array, so writes through it reach the original, and it keeps the whole array alive. The growth factor is implementation behavior |
| Slice functions (1.21+) | `slices.Insert`, `slices.Delete` | O(n) | `slices.Delete` zeroes the vacated tail elements (1.22+) |
| | `slices.Contains`, `slices.Index` | O(n) | |
| | `slices.Sort`, `slices.SortFunc` | O(n log n) | Not stable |
| | `slices.SortStableFunc` | O(n log n) comparisons | Stable |
| | `slices.BinarySearch`, `slices.BinarySearchFunc` | O(log n) | Returns the earliest position among equal elements, and whether it was found |
| | `slices.Compact` | O(n) | Removes consecutive duplicates only |
| Older sort API | `sort.Slice`, `sort.Sort`, `sort.SliceStable`, `sort.Search` | O(n log n); `sort.Search` O(log n) | `sort.Slice` and `sort.Sort` are not stable. `sort.Search` returns the smallest index where its predicate is true |
| Map | `map[K]V` | O(1) expected | Iteration order is unspecified, and the runtime varies it on purpose from one loop to the next. Not safe for concurrent writes: an unsynchronized concurrent write can stop the process with a fatal error that `recover` cannot catch |
| Set | `map[K]struct{}` | O(1) expected | There is no set type |
| Map functions | `maps.Keys`, `maps.Values` (1.23+), `clear` (1.21+) | O(n) to consume | `maps.Keys` returns an iterator (`iter.Seq`), not a slice; `golang.org/x/exp/maps.Keys` returned a slice. `slices.Sorted(maps.Keys(m))` gives sorted keys |
| Priority queue | `container/heap` over a type implementing `heap.Interface` | `Init` O(n), `Push`/`Pop`/`Fix`/`Remove` O(log n) | Min-heap by `Less`. `Fix` after changing an element's priority supports decrease-key when the element tracks its index. `Push` and `Pop` pass values as `any`, which can allocate per call |
| Linked list | `container/list` | O(1) insert and remove at a known element | A pointer chase per element; rarely right |
| String building | `strings.Builder`, `bytes.Buffer` | amortized O(1) per byte | `Grow(n)` when the size is known |
| Interning | `unique.Make` (1.23+) | Handle comparison O(1) | Canonical values for repeated strings or keys |
| Concurrent map | `sync.Map` | O(1) expected | Documented for two cases (keys written once and read many times, or goroutines working on disjoint keys); otherwise a `map` behind a `sync.Mutex` is usually as fast |
| Lazy initialization | `sync.Once`, `sync.OnceValue` (1.21+) | One-time initialization | |

Not in the standard library: ordered maps and sorted sets, deques, bitsets (beyond `math/big.Int`), LRU caches, tries. A deque or ring buffer over a slice, and a bitset over `[]uint64`, are small enough to write in the project with their own tests. For ordered data, a sorted slice with `slices.BinarySearch` serves read-mostly use (O(n) insert); one with frequent inserts and deletes needs a balanced tree or B-tree written in the project with its own tests, or one the project already depends on.

### Packages

These are dependencies (rule 7). Besides what the project declares and what the developer names, they are the only packages to consider, whether or not `go.mod` declares them: use a declared one like the standard library, and propose an undeclared one when it beats what the standard library offers ("When the best technique is not available" in `ALGORITHM-ARSENAL.md`).

| Package | Provides | Watch for |
|---|---|---|
| `golang.org/x/sync` (Go project) | `errgroup` (`SetLimit` bounds concurrency), `singleflight` (one call for concurrent identical requests), `semaphore` | `errgroup.WithContext` cancels the context on the first error, so the other goroutines see cancellation; `singleflight` shares one result, and one error, among every waiting caller |
| `github.com/bits-and-blooms/bitset` | Dense bitset with population count and set operations | Grows to the largest index set, so an index from input sets its memory |

## Hidden costs

| Pattern | Cost | Fix |
|---|---|---|
| `s += piece` on a string in a loop | Copies the whole string each time: O(n²) | `strings.Builder` |
| `append` without capacity when the size is known | Repeated growth and copying | `make([]T, 0, n)`; cap a size that comes from input (and see "nil and empty slices" below) |
| `slices.Contains` or a linear search inside a loop | O(n·m) | A map built once (ordering trap) |
| `s = append([]T{x}, s...)` or `slices.Insert(s, 0, x)` as a queue | O(n) per operation | A ring buffer, or append at the end and read from a head index |
| `[]rune(s)` or `utf8.RuneCountInString(s)` in a loop | O(n) each call | Convert or count once; `len(s)` is bytes |
| `[]byte(s)` and `string(b)` conversions | Copy, usually with an allocation (the compiler skips some, such as `m[string(b)]` lookups: implementation behavior) | Keep data in one form; `strings`/`bytes` functions take either |
| A small subslice or substring of a large one kept long-term | Keeps the whole backing array alive | `slices.Clone`, `strings.Clone` (1.20+), or `copy` into a new slice |
| `for _, v := range xs` over large structs | Copies each element | `for i := range xs` and use `&xs[i]` (writes then reach the slice: check the contract) |
| `fmt.Sprintf`, `fmt.Sprint` in hot loops | Reflection and allocation | `strconv.AppendInt`, `strconv.Itoa`, or appending to a reused `[]byte` |
| `regexp.MustCompile` inside a function | Recompiles on every call | A package-level variable |
| Values converted to an interface (`any`, `heap.Interface`, `sort.Interface`, `fmt` arguments) | Usually a heap allocation per conversion, and calls that cannot be inlined | Generic functions (`slices.SortFunc`) or concrete types |
| `encoding/json` into `map[string]any` or `interface{}` | Reflection and an allocation per value | Decode into structs; stream with `json.Decoder` |
| `defer` inside a loop | Every deferred call waits for the function to return, holding its resources | Move the loop body into a function |
| A goroutine per item with no limit | Memory for each goroutine's stack, scheduler load, and unbounded fan-out to other systems | A fixed worker pool, or `errgroup.SetLimit` |
| A channel send per tiny item | Synchronization on every operation | Send batches |
| `fmt.Println` or writes to `os.Stdout` or a file in a loop | A system call per write (`*os.File` is unbuffered) | `bufio.Writer` with `Flush` (a behavior change for interactive output or on crash: "Buffering" in `BEHAVIOR-TRAPS.md`) |
| Small reads from a file or connection | A system call per read | `bufio.Reader` or `bufio.Scanner` (whose default token limit is 64 KiB: a longer line fails with `ErrTooLong`, so keep or raise the original's limit deliberately) |
| `time.After` in a loop that usually exits another way | Each timer stays alive until it fires, unless the main module's `go` line is 1.23 or later | One `time.Timer` reset per iteration |
| Map with a large struct or long string key | Hashes and compares the whole key on every lookup | A smaller key or an ID |
| A map that grew large and then had most entries deleted | Memory is not returned (maps do not shrink) | Copy the live entries into a new map |

### Input handling and security

- **Number parsing.** `strconv.Atoi` and `ParseInt` accept ASCII digits with an optional `+` or `-`, no whitespace, and return an error with `ErrRange` on overflow. With base 0, `ParseInt` also accepts `0x`, `0o`, `0b`, leading-zero octal, and underscores between digits. `ParseFloat` accepts `NaN`, `Inf`, and `Infinity` in any case, hexadecimal floats, and underscores wherever Go's literal syntax allows them, with no prefix needed (`"1_000"` parses as 1000). `unicode.IsDigit` is true for non-ASCII digits. A hand-written parser has to match all of this.
- **Conversions never fail.** Integer conversions truncate or wrap silently; converting an out-of-range floating-point value to an integer gives an implementation-dependent result. Replacing a checked parse with a conversion turns an error into a wrong value.
- **Regular expressions.** `regexp` is RE2: linear time in the input, no backreferences or lookaround, and it rejects repetition counts above 1000. A pattern from another engine may mean something different. Escape input with `regexp.QuoteMeta`.
- **Hash flooding.** The runtime seeds map hashing randomly per map (implementation behavior), so chosen keys do not degrade `map`. A hash table written in the project, or a package's non-seeded hasher, does not have this protection.
- **Recursion.** Goroutine stacks grow, up to a limit (`runtime/debug.SetMaxStack`); exceeding it stops the process with a fatal error, not a panic `recover` catches. `encoding/json` limits nesting depth during decoding (implementation constant); a hand-written recursive parser needs its own limit.
- **Case conversion.** `strings.ToUpper` and `ToLower` map rune by rune and can change the byte length; `strings.EqualFold` compares case-insensitively without allocating.
- **Code that runs during build and test.** `go test` runs every `init` function and `TestMain` in the packages tested. `go generate` runs the commands in `//go:generate` comments (only when invoked). cgo runs the C compiler with flags from `#cgo` lines. The `go` command downloads modules, and with `GOTOOLCHAIN=auto` (the default) a newer toolchain when `go.mod` asks for one: in a sandbox set `GOTOOLCHAIN=local` and `GOPROXY=off` (with `-mod=vendor` when the project vendors its modules), so a missing module or toolchain fails instead of reaching the network.

## Bit manipulation

| Operation | Go |
|---|---|
| And, or, xor, and-not, shifts | `&`, `\|`, `^`, `&^`, `<<`, `>>` (arithmetic for signed, logical for unsigned); unary `^x` is bitwise not |
| Popcount, trailing / leading zeros | `math/bits`: `OnesCount64`, `TrailingZeros64`, `LeadingZeros64`, `Len64` |
| Rotation, reversal | `bits.RotateLeft64` (a negative count rotates right), `bits.Reverse64`, `bits.ReverseBytes64` |
| Wide arithmetic | `bits.Add64`, `bits.Sub64`, `bits.Mul64`, `bits.Div64` (carry, borrow, 128-bit product) |

`TrailingZeros64(0)` and `LeadingZeros64(0)` return 64, unlike the C builtins. Shifting by at least the width is defined (0, or all sign bits for a negative signed value); a negative shift count panics at run time. Integer overflow wraps silently in every integer type.

## Go-specific traps

- **Map iteration order is unspecified and varies between loops.** A map cannot replace a structure whose iteration order the output exposed; output built by ranging over a map needs sorting to be deterministic, and code whose output already varied that way still does.
- **Sort stability.** `slices.Sort`, `slices.SortFunc`, `sort.Slice`, and `sort.Sort` are not stable; `slices.SortStableFunc` and `sort.SliceStable` are. Moving from `sort.SliceStable` to `slices.SortFunc` reorders ties.
- **nil and empty slices differ in output.** `encoding/json` writes a nil slice as `null` and an empty one as `[]`; `reflect.DeepEqual` treats them as different. Preallocating with `make([]T, 0, n)` where the original returned nil for no results changes the JSON and the tests that compare it. Keep which one the original returned. The same holds for nil and empty maps.
- **Slice aliasing.** `append` writes into the existing backing array when it has room, so two slices from one array can overwrite each other; returning or caching a subslice lets callers and the cache change each other's data. A full slice expression `s[i:j:j]` limits the capacity so the next `append` copies.
- **Loop variables.** From Go 1.22 each iteration has its own variable, but only in modules whose `go.mod` says `go 1.22` or later; earlier modules share one variable across iterations, so closures and goroutines started in the loop see the last value. Raising the `go` line changes behavior.
- **Interfaces holding nil pointers are not nil.** A function returning a typed nil pointer as an `error` returns a non-nil error.
- **Floating-point keys.** A NaN key can be inserted repeatedly and never found; `-0.0` and `0.0` are the same key.
- **Panics in goroutines** stop the whole process; a `recover` in the goroutine that started them does not catch them. Moving work into goroutines changes which panics a caller could recover, and the order of side effects and errors.
- **Integer division** truncates toward zero, and `%` takes the sign of the dividend; a power-of-two mask is not the same as `%` for negative values.
- **`time.Time` comparison.** `==` compares the monotonic clock reading and location too; use `Equal`. Caching a `time.Time` changes what `time.Since` measures.
- **`sync.Pool` objects can be dropped at any garbage collection,** and a reused object keeps its old contents until reset. A pool is a cache whose entries disappear, never a place to keep state.
- **Escape analysis and inlining are compiler behavior.** `go build -gcflags=-m` shows what escapes to the heap and what is inlined, for this compiler version only; measure instead of relying on it.

## Testing and benchmarking

- **Tests:** `go test ./...`, usually table-driven. Read `TestMain` and every `init` function in the packages before running them.
- **Testing an extracted function:** a test file in the same package (`package foo` in `foo_test.go`) sees unexported identifiers; an `export_test.go` file can expose one to external `foo_test` tests without changing the package's API.
- **Property-based testing and fuzzing:** native fuzzing (`func FuzzX(f *testing.F)`, `go test -fuzz`, 1.18+) needs no dependency and works well for differential tests: call the original and the new version on each generated input. `pgregory.net/rapid` if already present; otherwise a seeded `math/rand/v2` generator.
- **Race detector:** run differential tests of anything concurrent with `go test -race`. `testing/synctest` (1.25+) runs code that uses time and goroutines in an isolated bubble with a fake clock.
- **Benchmarks:** `func BenchmarkX(b *testing.B)` with `b.Loop()` (1.24+), which keeps the compiler from removing the work, or the `b.N` loop with results stored to a package-level variable; `-benchmem` reports allocations; `-count=10` gives repeated samples for an A/A comparison. `benchstat` (`golang.org/x/perf/cmd/benchstat`) compares runs but is an install.
- **Profiling:** `go test -cpuprofile`, `-memprofile`, `-blockprofile`, `-mutexprofile`, read with `go tool pprof`; `runtime/trace` for scheduling and latency. `net/http/pprof` exposes profiles over HTTP: never add it to a server that faces a network.
- **Verification beyond tests** ("Verification levels" in `DIFFERENTIAL-TESTING.md`): Gobra (a verifier for Go with specifications in comments) where the project already uses it; otherwise bounded exhaustive checks with native fuzzing's seed corpus plus property checks.
- **Constant-time comparison:** `crypto/subtle.ConstantTimeCompare` or `hmac.Equal`, not `==` or `bytes.Equal` on secrets. Both return early when lengths differ, so they hide the contents but not the length.
