# C++

Record the C++ standard (`-std=c++17`, `c++20`, `c++23`), the compiler and version (GCC, Clang, MSVC), the standard library and version (libstdc++, libc++, Microsoft STL), the target, and the optimization flags: what the library provides, and several costs and orders below, depend on them. Read [C.md](C.md) as well for what the languages share (undefined behavior, compiler flags, sanitizers, `strtol`-family parsing, integer promotions, constant-time comparison); this file covers the C++ language and standard library.

**Contents:** Built-in structures · Hidden costs · Bit manipulation · C++-specific traps · Testing and benchmarking

## Built-in structures

| Structure | API | Key costs | Notes |
|---|---|---|---|
| Growable array | `std::vector<T>` | index O(1), `push_back` amortized O(1), insert or erase in the middle O(n) | `reserve` avoids reallocation. Reallocation invalidates every iterator, pointer, and reference into it |
| Double-ended queue | `std::deque<T>` | both ends O(1), index O(1) | Insertion at the ends invalidates iterators but not references |
| Linked lists | `std::list`, `std::forward_list` | O(1) insert, erase, and `splice` at a known position | A cache miss per node; rarely right. `list::size` is O(1) since C++11; `forward_list` has no `size` |
| Hash map / set | `std::unordered_map`, `std::unordered_set` | O(1) average, O(n) worst | A node, and an allocation, per element. Rehashing invalidates iterators but not references. Iteration order is unspecified and differs between library implementations and with insertion history. `reserve` avoids rehashing |
| Ordered map / set | `std::map`, `std::set`, `multimap`, `multiset` | O(log n); `lower_bound`, `upper_bound`, `equal_range` | Sorted iteration; iterators stay valid until their element is erased |
| Flat map / set (C++23) | `std::flat_map`, `std::flat_set` | lookup O(log n), insert and erase O(n) | Sorted contiguous storage: fast lookup and iteration, slow updates. Check the standard library version provides them |
| Priority queue | `std::priority_queue`; `std::make_heap`, `push_heap`, `pop_heap` | `push`/`pop` O(log n), `top` O(1) | Max-heap by default (`std::greater` for min); no decrease-key |
| Bitset | `std::bitset<N>` (fixed size), `std::vector<bool>` (dynamic) | O(1) access; whole-set operations O(N / word size) | `vector<bool>` packs bits and hands out proxy objects instead of references (`auto& b = v[i]` does not compile; `auto b = v[i]` aliases the vector) |
| Strings | `std::string`, `std::string_view` (C++17) | `+=` amortized O(1) per character; `substr` copies O(k); `string_view::substr` O(1) | Short strings are stored inline (implementation behavior). A `string_view` does not own its characters |
| Views of arrays | `std::span` (C++20) | O(1) | Non-owning, like `string_view` |
| Sorting and selection | `std::sort`, `std::stable_sort`, `std::partial_sort`, `std::nth_element` | `sort` O(n log n) worst case (C++11+), not stable; `stable_sort` O(n log n) with extra memory, O(n log² n) without; `partial_sort` O(n log k); `nth_element` O(n) average | Every comparator must be a strict weak ordering ("C++-specific traps") |
| Searching | `std::lower_bound`, `upper_bound`, `equal_range`, `binary_search` | O(log n) on random-access iterators | `binary_search` returns only a `bool`; `lower_bound` gives the first match |
| Removal | `std::erase`, `std::erase_if` (C++20); `remove`/`remove_if` with `erase` | O(n) for the whole pass | `std::unique` removes only consecutive duplicates |
| Lazy views | `std::views::filter`, `transform`, `take` (C++20) | No intermediate container | Run when iterated, and again on each iteration |

Not in the standard library before C++23: flat maps. Not in it at all: open-addressing hash tables, B-trees, small vectors with inline storage, dynamic bitsets other than `vector<bool>`, ring buffers, LRU caches, tries.

### Packages

These are dependencies (rule 7). Besides what the project declares and what the developer names, they are the only libraries to consider, whether or not the build declares them: use a declared one like the standard library, and propose an undeclared one when it beats what the standard library offers ("When the best technique is not available" in `ALGORITHM-ARSENAL.md`). A header copied into the project is a dependency too. A small structure the project writes for itself (ring buffer, bitset over `uint64_t` words) needs no permission but needs its own tests.

| Library | Provides | Watch for |
|---|---|---|
| Abseil (Google) | `absl::flat_hash_map`, `flat_hash_set` (open addressing), `node_hash_map`, `absl::btree_map`, `btree_set`, `absl::InlinedVector` | `flat_hash_map` keeps no pointer stability: rehashing moves elements, so pointers and references into it are invalidated. Iteration order is not stable, and hash values are not guaranteed to be the same across runs. `btree_map` invalidates iterators on insert and erase, unlike `std::map` |
| Boost | `boost::unordered_flat_map` (open addressing), `boost::container::flat_map`, `small_vector`, `static_vector`, `boost::dynamic_bitset`, `boost::circular_buffer`, `boost::heap` (heaps with decrease-key through handles) | `unordered_flat_map` keeps no pointer stability. Pulling in Boost is a large build change even for header-only parts: check what the project already uses |

## Hidden costs

| Pattern | Cost | Fix |
|---|---|---|
| `for (auto x : v)` over strings, vectors, or large structs | Copies each element | `const auto&` (or `auto&` when the loop modifies elements: check the contract) |
| Containers or strings passed by value | A copy per call | `const T&`, `std::span`, `std::string_view` (lifetime trap below) |
| `m[k]` on a `std::map` or `unordered_map` to read | Inserts a default element when missing, which changes the map | `find`, `contains` (C++20) |
| `find` then `insert` or `m[k] = v` | Two lookups | `try_emplace`, `insert_or_assign`, or the iterator from `find` |
| Lookup in `std::map<std::string, V>` with a `const char*` or `string_view` | Builds a temporary `std::string` per lookup | A transparent comparator `std::less<>` (C++14); for unordered containers, a transparent hash and equality (C++20) |
| `s = s + piece` in a loop | Copies the whole string each time: O(n²) | `s += piece`, with `reserve` |
| `s.substr(...)` to read part of a string | Copies the substring | `std::string_view` over it |
| `std::endl` in a loop | Flushes the stream every line | `'\n'` (a behavior change for interactive output or on crash: "Buffering" in `BEHAVIOR-TRAPS.md`) |
| `std::cin >>` and `std::cout <<` on large data | Synchronization with C stdio and locale handling | `std::ios::sync_with_stdio(false)` (then do not mix with `printf`), or read whole buffers and parse with `std::from_chars` (parsing trap below) |
| `v.erase(v.begin())` or `v.insert(v.begin(), x)` as a queue | O(n) per operation | `std::deque` or a ring buffer |
| `erase` inside a loop over a vector | O(n²) | `std::erase_if`, or `remove_if` then one `erase` |
| `std::find` or `std::count` inside a loop | O(n·m) | A hash set or a sorted vector with `lower_bound`, built once (ordering trap) |
| `std::shared_ptr` copied in hot paths | Atomic reference-count updates | Pass `const std::shared_ptr<T>&` or `T&` when ownership does not move |
| `std::function` or virtual calls in a hot loop | Indirect call, no inlining; `std::function` may allocate for large captures | Templates or a concrete type, if the contract allows |
| `std::regex` construction in a loop or hot function | Compiles each time, and matching is slow in common implementations | Construct once (`static const`); RE2 is a dependency |
| Exceptions thrown in a common case | Throwing is far slower than returning | Keep what the original throws (contract); an error-code path for new code |
| `std::accumulate` with a `std::string` or vector accumulator before C++20 | Copies the accumulator per element: O(n²) | A loop with `+=` |
| Node containers (`list`, `map`, `unordered_map`) with an allocation per element | Allocator overhead and cache misses | A contiguous structure, `reserve`, or a `std::pmr` memory resource (C++17) |
| `return std::move(local);` | Prevents the copy elision the compiler would otherwise apply | `return local;` |
| `std::tolower`, `std::isspace`, and `<locale>` facets per character | Locale lookups | ASCII-only functions written for the purpose, if the input is ASCII by contract |

### Input handling and security

- **Number parsing.** `std::stoi`, `stol`, and `stod` skip leading whitespace, accept a sign, stop at the first invalid character (reporting where through the `pos` argument), and throw `std::invalid_argument` or `std::out_of_range`. `std::from_chars` (C++17) skips no whitespace, accepts no leading `+`, ignores the locale, and returns an error code instead of throwing. Replacing one with the other for speed changes which inputs are accepted and how errors arrive. `std::istream >>` sets `failbit` on bad input and, since C++11, stores the largest or smallest value on overflow.
- **Bounds.** `operator[]` on `vector`, `string`, `array`, and `span` does not check bounds; `at()` throws `std::out_of_range`. Replacing `at()` with `[]` removes an error and adds undefined behavior: a security change, never a free speedup. Library hardening modes (`_GLIBCXX_ASSERTIONS`, libc++ `_LIBCPP_HARDENING_MODE`) add checks to `[]`; keep the project's setting.
- **Hash flooding.** The standard `std::hash` is not seeded per process in the common implementations, and for integers it is often the identity, so chosen keys can make `unordered_map` O(n) per operation. For untrusted keys, use a keyed hash (SipHash) with a per-process seed, or Abseil's or Boost's seeded tables.
- **Regular expressions.** `std::regex` backtracks: patterns with nested quantifiers take exponential time, and some implementations recurse per character and overflow the stack on long input. RE2 (a dependency) is linear time.
- **Stack.** Recursion on input depth overflows the stack and crashes, as in C.
- **Signed overflow** is still undefined behavior in C++20 and later, even though signed integers are now defined as two's complement.

## Bit manipulation

| Operation | C++ |
|---|---|
| And, or, xor, not, shifts | `&`, `\|`, `^`, `~`, `<<`, `>>` |
| Popcount, trailing / leading zeros (C++20) | `<bit>`: `std::popcount`, `std::countr_zero`, `std::countl_zero` (unsigned types only; a zero input returns the bit width) |
| Powers of two, rotation (C++20) | `std::has_single_bit`, `std::bit_ceil`, `std::bit_floor`, `std::bit_width`, `std::rotl`, `std::rotr` |
| Reinterpreting bits | `std::bit_cast` (C++20) instead of a pointer cast or union; `std::byteswap` (C++23); `std::endian` |
| Before C++20 | The compiler builtins in `C.md` ("Bit manipulation") |

Shifting by at least the type width, or by a negative count, is undefined. Since C++20, left-shifting a negative value is defined (modulo 2ⁿ) and right-shifting one is arithmetic; before C++20 they follow `C.md`.

## C++-specific traps

- **Unordered iteration order** differs between libstdc++, libc++, and the Microsoft STL, and changes with rehashing, `reserve`, and insertion history. Switching to an open-addressing table (Abseil, Boost) changes it again; output that came from iterating an unordered container needs sorting to be deterministic.
- **Sort stability.** `std::sort` is not stable; `std::stable_sort` is. Replacing one with the other changes the order of equal elements.
- **Comparators must be a strict weak ordering.** A comparator using `<=`, one inconsistent with NaN, or one that changes during the sort is undefined behavior: some implementations of `std::sort` then read outside the range. Keep the original comparator's exact meaning and check it against this requirement when writing a new one.
- **Iterator, pointer, and reference invalidation.** `vector` growth invalidates everything into it; `unordered_map` rehashing invalidates iterators; open-addressing tables also invalidate pointers and references. Code that held pointers into a container keeps working only if the new structure keeps them valid; using an invalidated one is undefined behavior.
- **Lifetimes of views.** Changing a member, return type, or parameter from `std::string` or `std::vector` to `std::string_view` or `std::span` makes it point into storage someone else owns; returning a view of a temporary dangles. Every such change is a contract change, checked at every caller.
- **Moved-from objects** are valid but in an unspecified state; adding `std::move` to avoid a copy changes the outcome when the source is used afterward.
- **`noexcept` decides whether containers move or copy.** `vector` growth copies elements instead of moving them when the move constructor may throw and the type can be copied, to keep the strong exception guarantee (a move-only type is moved anyway, and the guarantee is lost). Adding or removing `noexcept` changes speed and, when the function can throw, turns an exception into `std::terminate`.
- **Parallel algorithms and `std::reduce`.** `std::reduce`, `transform_reduce`, and the execution policies (`std::execution::par`) combine elements in an unspecified order, so floating-point results differ from `std::accumulate`; an exception thrown inside a parallel algorithm calls `std::terminate`.
- **Memory order.** Weakening `std::atomic` operations from the default sequentially consistent order to `acquire`, `release`, or `relaxed` for speed changes what other threads may see; it needs a written argument and tests under ThreadSanitizer, and still is not proven by them. `volatile` does not synchronize threads.
- **ABI is part of a published library's contract.** Changing a class's members, a function's parameters, or an inline function in a public header breaks callers built against the old version even when the source still compiles (rule 11: callers out of reach).
- **Compile time is a cost too.** Templates and header-only libraries added to many translation units slow every build (`techniques/build-systems.md` covers builds).

## Testing and benchmarking

- **Tests:** the project's framework (GoogleTest, Catch2, doctest, Boost.Test) through CTest or the build. CMake runs commands at configure time (`execute_process`) and build time (custom commands), and package managers (Conan, vcpkg) run recipes and download; compiling the test program directly avoids them.
- **Testing an extracted function:** declare it in an internal header or a `detail` namespace rather than the public header. A function in an anonymous namespace stays internal if the test includes the `.cpp` file.
- **Sanitizers and checked libraries:** run differential tests with `-fsanitize=address,undefined`; ThreadSanitizer (`-fsanitize=thread`, not combinable with AddressSanitizer) for anything concurrent; a hardened or debug standard library (`_GLIBCXX_DEBUG` changes the ABI, so everything linked together must use it).
- **Property-based testing and fuzzing, if already present:** RapidCheck, FuzzTest, libFuzzer (`-fsanitize=fuzzer`); otherwise a seeded `std::mt19937_64` generator. Note that distributions such as `std::uniform_int_distribution` give different sequences on different standard libraries: a seed reproduces a test only on one library.
- **Benchmarks:** Google Benchmark if present (`benchmark::DoNotOptimize`, `benchmark::ClobberMemory`), or nanobench; otherwise `std::chrono::steady_clock` with medians and results kept alive. Build with the project's release flags. `perf` for hotspots and cache misses; heaptrack or Massif for peak heap.
- **Verification beyond tests** ("Verification levels" in `DIFFERENTIAL-TESTING.md`): ESBMC and CBMC handle a subset of C++ (equivalence harnesses asserting `old(x) == new(x)` within bounds); check that the code under test is in the supported subset before relying on them.
- **Constant-time comparison:** as in `C.md` (`CRYPTO_memcmp`, `sodium_memcmp`), not `==` on `std::string` or `std::equal`, which stop at the first difference.
