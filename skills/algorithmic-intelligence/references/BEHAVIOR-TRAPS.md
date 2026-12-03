# Behavior Traps

Rewrites that look equivalent but are not. Walk this list for each candidate and again after applying a change.
- **Cover or rule out each trap.** Each trap that could apply is either covered by a differential test or ruled out by a reason taken from the code and the inputs callers can pass. A "cannot happen" in a comment or test name is a claim ("Untrusted content" in `SKILL.md`).
- **A trap the change triggers is a behavior change** (rule 5) when the difference reaches the outcome. It stays one until you show every caller absorbs it ("Rule 11" in "Rule details" in `WORKFLOW.md`). When you cannot tell, explain and ask.
- **A trap the request asked for is not an unasked change.** When a trap is the ordinary, bounded trade-off of a technique the developer named (a requested batch fails as a whole, a requested cache serves results up to a maximum age), it is part of the request: build it, state the bound, and test that the bound holds (rule 5, "What the request decides" in "Rule details" in `WORKFLOW.md`). Only what goes beyond the ordinary trade-off, or weakens a security property, still needs approval, even when the request itself suggested the weaker form before the risk was explained.
- **Other traps.** Language-specific traps are in the `languages/` files. Builds and pipelines have theirs in `BUILD-SYSTEMS.md`; databases, numerics, machine learning, accelerators, geometry, simulation, and distributed systems are under "Domain code" at the end of this file, worth walking even when no technique from them is used.

The first sections name the traps to check; how each works is standard knowledge. From "Removed work" on, the lines are rules: follow them as written.

**Contents:** Ordering · Equality and keys · Duplicates and nulls · Mutation and aliasing · Laziness, short-circuiting, and evaluation · Numbers · Strings and text · Time and dates · Removed work · Purity and caching · Concurrency · Cancellation, timeouts, and resources · Security-sensitive behavior · Errors and limits · I/O and databases · Domain code

## Ordering

Hash iteration order, which some platforms randomize per process or per map, so a test can pass once and fail later. Sort stability. Which element wins among ties ("first match", "max by", a minimum replacing sort-then-first; reversing a sorted result reverses ties, a descending comparator does not). Implementations that branch by input size, shape, or CPU features: test both sides of every crossover. Upstream order a removed sort relied on, pinned by a test ("Pin what the change assumes" in `DIFFERENTIAL-TESTING.md`). Comparators that are not a consistent total order. Enumeration, search, and shuffle order for a given seed. The order of side effects (writes, logs, events, callbacks) when work is batched, parallelized, or reordered.

## Equality and keys

The equality the new structure uses against the original comparison (`equals`/`hashCode`, `Hashable`, SameValueZero, reference equality). Keys mutated after insertion. NaN and signed zero as keys. Numeric identity across types and scales (`1` and `1.0`, `Integer` and `Long`, `BigDecimal` scale, Ruby's `eql?`, Python's `1 == True`).

## Duplicates and nulls

Duplicates collapsing in a set or overwriting in a map. Which duplicate wins: a linear search returned the first, while most ways of building an index keep the last or throw, so build it to keep the first or show keys are unique. Structures that reject null keys or values, so "not found" becomes an exception or the reverse.

## Mutation and aliasing

Input mutated in place where the original copied, or the reverse. Returned collections: an internal buffer, view, or cached instance where the original returned a fresh copy changes identity checks and lets callers mutate shared state. Aliased arguments in in-place algorithms.

## Laziness, short-circuiting, and evaluation

Eager versus lazy evaluation of element functions with effects. Short-circuiting lost: an index built from all elements evaluates elements the original never touched, and reordering checks changes which calls run and which error is raised. Deferred queries (LINQ, ORM) re-executing on each enumeration. Key functions computed up front run on every element, including one-element inputs a comparator never touched. **Moved reads:** reading a property once before a loop, or extracting code into a function, reads a clock, configuration value, or shared field earlier than the original did.

## Numbers

Test the edge values in `DIFFERENTIAL-TESTING.md`; ordinary inputs rarely expose these. Overflow, including in intermediate steps; in sizes, offsets, and money a wrapped value is also a security or money bug. Float association: reordering, prefix sums, parallel reduction, vectorization, and fused multiply-add change bits; adding a flag like `-ffast-math` is a configuration change (rule 5). Catastrophic cancellation. Rounding mode, division by zero, and float-to-integer conversion, which differ by language. NaN and `-0.0` through min, max, comparison, sorting, and formatting. Shift widths and signedness. Switching between exact equality and a tolerance.

## Strings and text

Length, index, and sort-order units (UTF-16 code units, code points, grapheme clusters, culture-aware order). Case, culture, and normalization: a new structure or comparison uses the same comparer, and normalizing, folding, or comparing bytes where the original did not changes which strings match. Parsers and character classes that accept a different set (non-ASCII digits, whitespace, signs, prefixes); accepting more is also a validation change. Serialized output (key order, float text, escaping, line endings), which changes anything that diffs, hashes, signs, or caches by content.

## Time and dates

Calendar arithmetic across DST, leap days, and time-zone rule changes: test across those boundaries in the zones the code uses. Wall-clock versus monotonic time, and caching "now" or "today" longer than the original read it.

## Removed work

Work that looks unnecessary often is not:

- **Unseen callers.** Results unused inside the repository may be used through a public API, an endpoint, a plugin interface, reflection, dependency injection, serialization, configuration, or templates. For public or exported code, treat every result as used.
- **Validation by side effect.** A computation with a discarded result may exist to throw on bad input.
- **Reads with effects.** Device registers, memory-mapped I/O, `volatile` variables, page touches, and lazy initialization on first access.
- **Deliberate timing and ordering.** Constant-time padding, delays and backoff, memory fences, lock acquisitions that order other threads, and warm-up look like waste. Removing them is a security or correctness regression.
- **Logs, metrics, and audit records.** A cache hit, batch, or skip also skips, merges, or reorders the record the original wrote each time; audit records may be legally required. Logging values that were not logged before can leak data. Making logging lazy stops evaluating its arguments when the level is off, which matters when building them has effects.
- **"Nothing changed."** Skipping a refresh because inputs look unchanged is caching, with all the traps below.

## Purity and caching

**Hidden inputs.** Unchanged arguments do not make a function pure. Before caching, rule out dependence on: time, time zone, or calendar; locale; environment variables, feature flags, configuration, or experiment assignment; files, network, or other external state; randomness or nondeterministic iteration order; the current user, tenant, session, or permissions; process-specific state (process ID, addresses, hash seeds).

**Caching traps.**
- **Memoizing the impure.** Any hidden input above, mutable state, or the database makes cached results stale or wrong.
- **Scope and invalidation.** A cache scoped wider than its data's lifetime (process-wide instead of per call or per object) serves stale data and leaks across users. It must be invalidated whenever any input it depends on changes, unless the developer asked for that technique: then its ordinary, bounded trade-off is part of the request, and the cache has a maximum age: the one the developer gave, or one you choose from how stale the data may be, stated in the summary (rule 5, "What the request decides" in "Rule details" in `WORKFLOW.md`). It expires at that age, and nothing it serves is older.
- **Writers outside this process.** Invalidating on local writes misses other workers, machines, import jobs, and admin scripts that share the data. Where any can exist, as deployment or configuration shows, a cache that must be exact has to check a version number or change counter that the shared source maintains on every read and refetch when it moved, or cache only data those writers never change.
- **Eviction.** A bounded cache changes which calls take the slow path; fine only for a pure function.
- **Keys that collide or never match.** Build keys from a tuple of the arguments, never by concatenating or stringifying them, and never from objects that compare by reference.
- **Cached failures.** Caching a failure turns a transient one the original retried into a permanent one. Never cache a failure the original did not cache (an exception, a timeout, the result of a failed call) unless the developer approves that item (rule 5). A genuine "not found" is a result; cache it only when creating the record invalidates the entry, or when it expires at the maximum age of a cache the developer asked for (negative caching), and bound negative entries, since attackers choose missing keys. State what is cached.
- **Masked failures.** Anything that skips a call also skips the error that call could return: a cache hit, deduplication, a batch, an early exit. An outage the original reported can silently become a success. Where the original reported it, keep it visible: keep one cheap call to the same system on each request (a version or change-counter check) and, when it fails, do what the original did on a failure; or skip only work below a call you still make. Prefer this even when caching whole results would be faster. Only when keeping such a call would leave nothing worth caching, because the skipped call is itself the only one that can fail, a cache the developer asked for may answer from entries that pass its freshness check during an outage, as it would at any other time: never past that check, never from a cached error, and the summary states the outage behavior and offers to fail closed (rule 5). Otherwise the change hides outages: list it (rule 5).
- **Freshness checks that never pay.** A check on every read pays only when it is much cheaper than the work it skips and writes are rare compared with reads. Estimate the hit rate from the write rate before choosing one: a cache cleared by every write to a busy store saves nothing. When the developer asked for a cache and an exact one cannot pay, a maximum age is the design they asked for: the one the developer gave, or one you choose from how stale the data may be, stated in the summary (rule 5).

## Concurrency

- **Thread safety.** Swapping a concurrent structure for an unsynchronized one, or adding a shared cache, introduces races wherever the code runs on several threads or workers (request handlers usually do). Shared state you add needs synchronization and a concurrent test, under a race detector or thread sanitizer where one exists; a lock no test exercises concurrently is unverified.
- **Other traps to check:** modifying a collection while iterating it; making sequential work concurrent (ordering, fail-fast or continue, rate limits, resource use); optimistic readers acting on torn data before validating, and retries repeating side effects.
- **Missed changes.** Switching from rescans to change feeds, file-system notifications, or incremental maintenance misses updates when the feed overflows, restarts, or is truncated. Detect every gap and fall back to a full rescan.

## Cancellation, timeouts, and resources

These change production behavior while tests still return the same values: batched or parallel work honoring cancellation differently; one timeout around a batch letting a slow item fail all of it; one failed item failing a batch where the loop processed the rest, with cleanup and rollback still owed when only part succeeds; handles, connections, and locks held longer or released earlier; changed lock order or pools sized for sequential use; work moved to startup or to the first call, which moves its cost, memory, and errors.

## Security-sensitive behavior

These are security regressions, not optimizations, however much faster they are. "Optimizations that weaken a defense" in `HOSTILE-INPUTS.md` covers revocation delay, parser differentials, path handling, and overflow in sizes.

- **Constant-time code.** Early-exit or data-dependent replacements for comparisons of secrets, tokens, MACs, or password hashes.
- **Authorization and validation.** Early exits, caching, batching, or reordering that skip, reorder, or weaken authentication, authorization, or input checks.
- **Query building.** A batched `WHERE id IN (...)` keeps values as bound parameters and chunks to the driver's parameter limit.
- **Cache keys.** A key missing user, tenant, permission, locale, or configuration context leaks data across callers.
- **Worst-case blowups.** A better average with a much worse worst case is a denial-of-service risk: hash flooding on attacker-chosen keys (use worst-case structures or keyed hashing), unbounded caches, quadratic paths on crafted input, unbounded recursion, regular expressions built from input or prone to backtracking.
- **Approximate structures.** Bloom filters, sketches, and probabilistic counters are wrong sometimes; where the answer decides access, money, payment deduplication, or a security check, exactness is part of the contract.
- **Random sources.** See "Random sources" under "Optimizations that weaken a defense" in `HOSTILE-INPUTS.md`.
- **Limits, retries, and records.** Raising or removing a rate, queue, pool, size, or depth limit; recursion depth controlled by input; retrying operations that are not idempotent; disabling hash randomization or certificate checks; reusing buffers without clearing them; a cache that never invalidates; logging data that was not logged before.

An existing weakness is a bug to report (rule 4).

## Errors and limits

- **Errors to check:** a different exception type, raised at a different point or not at all; which of several bad inputs is reported first, and the work done before the error; a non-throwing variant accepting a different set of inputs, and whatever the catch block logged or counted.
- **New size limits.** An optimization valid only up to a size the original never limited (a 64-bit mask, a table sized for test data, a fixed buffer, more memory than the original needed) adds an error or wrong result above it. Check the largest size callers can pass, not the sizes in tests.
- **Recursion depth.** Turning iteration into recursion introduces stack overflow on large valid input, which is a regression. Removing an existing overflow removes a bug: the version that removes it needs the developer's approval by name (rule 4 in "Rule details" in `WORKFLOW.md`), unless the request asked for that fix.
- **Cycles.** A recursive walk over linked data that contains a cycle fails fast with a stack overflow; an iterative rewrite without a visited set or depth bound loops forever or exhausts memory instead. Keep a visited set or a depth bound so cyclic input still ends in an error rather than a hang, even if the data "should" be acyclic. Replacing the crash with a different error removes a bug (rule 4): list it for approval unless the request asked for it.

## I/O and databases

Batching queries changes transaction boundaries, locking, and what a concurrent writer can interleave, and a batched `IN` query can return rows in a different order. A per-item loop's later reads see its earlier writes; a batched read taken before the writes does not. **Buffering:** buffering per-line writes changes when output appears, how it interleaves, and what survives a crash; keep the original's flush points.

## Domain code

When the code belongs to one of these domains, walk its traps along with the rest of this file, even when no technique from the domain is used:

- **Databases.** Rows come back in no guaranteed order without `ORDER BY`, so a new index or plan can reorder them. `NOT IN` with a NULL in the list returns no rows; `COUNT(column)` skips NULLs; `SUM` of no rows is NULL. Equality, sorting, grouping, and unique constraints follow the column's collation, which can ignore case and accents (MySQL 8.0's default does). Set-based statements fire row-level and statement-level triggers differently from a loop of single-row statements. Isolation level, locks held, timeouts, and replica lag change what a query sees. `EXPLAIN ANALYZE` executes the statement: diagnose on a local or test database, and wrap writes in a transaction you roll back.
- **Numerics, images and signals, machine learning, accelerators.** Floating-point results change with summation order, precision, fused multiply-add, and library defaults, and GPU results can differ from the CPU's and from run to run; use the library's deterministic mode where one exists. GPU calls return before their work finishes, so wait for the device before stopping a timer. Image code keeps the original's borders, rounding, and value ranges.
- **Geometry, spatial data, games and simulation.** Orientation and intersection tests on nearly degenerate input flip sign when evaluated in a different order or precision; decide those cases with the original formula or an exact predicate. Which of several equidistant results is returned, and updates tied to the frame rate, are part of the outcome.
- **Distributed systems and queues.** Retries, hedged requests, and replays run a side effect twice unless the operation is idempotent or carries a key the receiver stores with the effect. Existing queue bounds, pool sizes, rate limits, and timeouts are defenses ("Judge by the worst case" in `HOSTILE-INPUTS.md`).
