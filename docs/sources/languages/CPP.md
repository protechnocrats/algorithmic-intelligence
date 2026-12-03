# Sources for `skills/algorithmic-intelligence/references/languages/CPP.md`

Where each claim in that file comes from, for maintainers and reviewers. Not part of the installed skill. Section labels are from the C++ working draft (eel.is/c++draft/<label>); cppreference pages are at en.cppreference.com/w/cpp/<path>. Claims about what the common standard libraries do are implementation behavior and say so.

## Built-in structures

- `vector` costs and invalidation on reallocation: [vector.overview], [vector.modifiers]; cppreference container/vector ("Iterator invalidation").
- `deque` costs, and end insertion invalidating iterators but not references: [deque.overview], [deque.modifiers].
- `list::size` constant time since C++11: [container.reqmts] (`size` has constant complexity); `forward_list` without `size`: [forward.list.overview].
- Unordered containers: average and worst-case costs [unord.req.general] (table of requirements); rehashing invalidating iterators but not references or pointers: [unord.req.general] ("Rehashing invalidates iterators ... but does not invalidate pointers or references to elements"); `reserve`: [unord.map.overview].
- Ordered containers' O(log n) operations and iterator stability: [associative.reqmts.general], [associative.reqmts.except].
- `flat_map` and `flat_set` (C++23): [flat.map], [flat.set]; library support by version: cppreference "C++23 library features" compiler support table, libstdc++ status (gcc.gnu.org/onlinedocs/libstdc++/manual/status.html: both from GCC 15.1) and libc++ status (libcxx.llvm.org/Status/Cxx23.html: `flat_map` from LLVM 20, `flat_set` from LLVM 21).
- `priority_queue` as a max-heap, costs: [priority.queue]; heap algorithms: [alg.heap.operations].
- `vector<bool>` proxy references: [vector.bool].
- `string::substr` copying, `string_view::substr` constant time: [string.substr], [string.view.ops]. Small-string storage is implementation behavior (libstdc++ `basic_string.h`, libc++ `string`).
- `span` (C++20): [views.span].
- `std::sort` O(N log N) comparisons (C++11 onward): [sort]; `stable_sort` N log N with enough memory, N log² N otherwise: [stable.sort]; `partial_sort`: [partial.sort]; `nth_element` linear on average: [alg.nth.element].
- `lower_bound`, `upper_bound`, `equal_range`, `binary_search` returning `bool`: [lower.bound], [upper.bound], [equal.range], [binary.search].
- `std::erase`, `std::erase_if` (C++20): [vector.erasure] and the per-container erasure sections; `unique` removing consecutive duplicates: [alg.unique].
- Range views evaluated lazily: [range.filter], [range.transform].

## Packages

- Abseil: abseil.io/docs/cpp/guides/container ("Hash Tables": pointer stability, `node_hash_map`; "B-tree Ordered Containers": iterator invalidation on insert and erase); hash values not guaranteed stable across runs: abseil.io/docs/cpp/guides/hash; license Apache-2.0 (github.com/abseil/abseil-cpp/blob/master/LICENSE).
- Boost: `unordered_flat_map` (Boost 1.81 onward) www.boost.org/doc/libs/release/libs/unordered/ ("Open addressing containers", no pointer stability); Boost.Container `flat_map`, `small_vector`, `static_vector`; Boost.DynamicBitset; Boost.CircularBuffer; Boost.Heap (mutable heaps with handles, `update`, `decrease`, `increase`); Boost Software License 1.0 (www.boost.org/LICENSE_1_0.txt).

## Hidden costs

- Range-for copying when the declaration is not a reference: [stmt.ranged].
- `map::operator[]` inserting a value-initialized element: [map.access]; `unordered_map::operator[]`: [unord.map.elem]; `contains` (C++20): [associative.reqmts.general].
- `try_emplace`, `insert_or_assign` (C++17): [map.modifiers].
- Transparent comparators (C++14): [associative.reqmts.general] (`is_transparent`), cppreference utility/functional/less_void; heterogeneous lookup in unordered containers (C++20, P0919R3 and P1690R1): [unord.req.general].
- `std::endl` inserting a newline and flushing: [ostream.manip].
- `sync_with_stdio`: [ios.members.static].
- `std::accumulate` copying the accumulator before C++20 and moving it from C++20 (P0616R0): [accumulate].
- `std::regex` performance: implementation behavior; libstdc++'s executor is in `bits/regex_executor.tcc`.
- `shared_ptr` reference counts updated atomically: [util.smartptr.shared] (thread-safety of the control block, [util.smartptr.shared.general]).
- `std::function` small-object storage: implementation behavior ([func.wrap.func.con] permits allocation).
- `return std::move(local)` preventing copy elision: [class.copy.elision] (elision applies only to the name of a local object); compiler warnings `-Wpessimizing-move` (Clang, GCC).
- `std::pmr` memory resources (C++17): [mem.res].

## Input handling and security

- `std::stoi`, `stod` (call `strtol`/`strtod`, throw `invalid_argument` and `out_of_range`, report `pos`): [string.conversions].
- `std::from_chars` (no leading whitespace, no `+`, locale-independent, error code): [charconv.from.chars].
- `istream >>` failure and overflow storing the extreme value (C++11, LWG 696 and [facet.num.get.virtuals]).
- `operator[]` unchecked and `at()` throwing `out_of_range`: [sequence.reqmts] (optional operations table). Hardening modes: gcc.gnu.org/onlinedocs/libstdc++/manual/using_macros.html (`_GLIBCXX_ASSERTIONS`) and libcxx.llvm.org/Hardening.html.
- `std::hash` not required to be randomized (only within one execution): [unord.hash]. Identity hashing of integers and unseeded string hashing are implementation behavior: libstdc++ `bits/functional_hash.h`, libc++ `__functional/hash.h`.
- `std::regex` ECMAScript grammar with backtracking semantics: [re.grammar]; exponential cases are a property of backtracking matchers (see `docs/sources/techniques/strings-and-text.md`); stack overflow on long input in libstdc++: GCC bug 86164 (gcc.gnu.org/bugzilla/show_bug.cgi?id=86164), open as of 2026-12. RE2: github.com/google/re2.
- Signed integers as two's complement (C++20, P1236R1) with overflow still undefined: [basic.fundamental], [expr.pre] paragraph 4.

## Bit manipulation

- `<bit>` functions, unsigned-only constraints, zero returning the width: [bit.count], [bit.pow.two], [bit.rotate]; `bit_cast`: [bit.cast]; `byteswap` (C++23): [bit.byteswap]; `endian`: [bit.endian].
- Shift semantics from C++20 (left shift modulo 2ⁿ, arithmetic right shift; counts at least the width or negative undefined): [expr.shift].

## C++-specific traps

- Unordered iteration order unspecified: [unord.req.general]; it depends on bucket count, which changes on rehash.
- Strict weak ordering required by `sort` and the other comparison-based algorithms, violation undefined: [alg.sorting.general]. Out-of-range reads in practice: libc++ added checks for this (libcxx.llvm.org/Hardening.html, "strict weak ordering" checks).
- Moved-from library objects in a valid but unspecified state: [lib.types.movedfrom].
- `vector` growth using `move_if_noexcept` (copies only when the move may throw and the type is copyable; en.cppreference.com/w/cpp/utility/move_if_noexcept, Notes): [vector.modifiers] and [vector.capacity] ("If an exception is thrown other than by the move constructor of a non-Cpp17CopyInsertable T"); [utility.syn] (`move_if_noexcept`). A `noexcept` function that throws calls `std::terminate`: [except.spec].
- `std::reduce` generalized sum in unspecified order: [reduce]; exceptions in parallel algorithms calling `std::terminate`: [algorithms.parallel.exceptions].
- Memory orders: [atomics.order]. `volatile` not providing synchronization: [intro.races].
- ABI changes in shared libraries: the Itanium C++ ABI (itanium-cxx-abi.github.io/cxx-abi/abi.html) and GCC's ABI policy (gcc.gnu.org/onlinedocs/libstdc++/manual/abi.html).

## Testing and benchmarking

- CMake `execute_process` at configure time and `add_custom_command`: cmake.org/cmake/help/latest/command/execute_process.html and add_custom_command.html. Conan recipes run Python: docs.conan.io (recipe reference); vcpkg port files run CMake scripts: learn.microsoft.com/vcpkg.
- Sanitizers: clang.llvm.org/docs/AddressSanitizer.html, UndefinedBehaviorSanitizer.html, ThreadSanitizer.html (ThreadSanitizer cannot be combined with AddressSanitizer). `_GLIBCXX_DEBUG` changing the ABI: gcc.gnu.org/onlinedocs/libstdc++/manual/debug_mode_using.html.
- RapidCheck: github.com/emil-e/rapidcheck. FuzzTest: github.com/google/fuzztest. libFuzzer: llvm.org/docs/LibFuzzer.html.
- `std::mt19937_64` sequence fixed by the standard ([rand.predef]), while distributions are implementation-specified ([rand.dist.general]): the reason a seed reproduces a test only on one library.
- Google Benchmark `DoNotOptimize`, `ClobberMemory`: github.com/google/benchmark/blob/main/docs/user_guide.md. nanobench: nanobench.ankerl.com. `steady_clock`: [time.clock.steady].
- ESBMC C++ support: esbmc.org and its documentation; CBMC C++ support (partial): www.cprover.org/cprover-manual/.
- Constant-time comparison: see `docs/sources/languages/C.md`. `std::equal` and `std::string` comparison may stop at the first difference: [alg.equal] (at most N applications, no constant-time guarantee).
