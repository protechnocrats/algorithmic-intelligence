# Build Systems and Pipelines

Builds, CI jobs, code generation, test runs, and data pipelines repeat on every change, so work they redo when little has changed is paid on every run by everyone (rule 10). The goal is a run whose cost is proportional to what changed, with outputs identical to a clean full run. "Rules for every technique" in `WORKFLOW.md` applies throughout.

**Contents:** Find where the time goes · Rules for skipping and caching work · Behavior traps

## Find where the time goes

Time each step with the build tool's own profiler or trace before changing anything, and read the critical path: steps off it do not shorten the build. Report three numbers separately, because they have different causes and fixes:

- **Full build**: from a clean checkout and empty caches.
- **No-op rebuild**: run again with nothing changed. Anything above near-zero is work done regardless of inputs; the tool's "why did this run" output names the changed input.
- **Typical change**: edit one commonly changed file and rebuild. This is what developers wait for.

Measure at the data size production and CI see (rule 8). A step that copies, regenerates, or rescans data costs in proportion to that data: it looked cheap on a small fixture, a warm file cache, or a copy-on-write file system, and it is not cheap on a CI runner with a cold cache and an ordinary disk. Estimate such steps from bytes copied or rows processed at production size, label the estimate, and do not keep plainly unneeded work because it measured fast here.

## Rules for skipping and caching work

The usual techniques (a dependency graph that runs only affected steps, content hashes instead of modification times, early cutoff, writing outputs only when their content changed, layered and remote caches, incremental compilation, test selection, incremental and partitioned pipelines, watermarks) are standard. Each is valid only under these conditions:

- **Every input is declared.** An incremental build is correct only when it runs each step at most once, and only if the step transitively depends on an input that changed, with outputs equal to a clean build's. Inputs include files read, the tool and its version, flags and the command line, environment variables read, generated files consumed, and dependencies discovered at build time. A missing input ships stale output; an input that changes every run (a timestamp, an absolute path, a seed) defeats skipping.
- **Cache keys cover everything that changes the output**: input contents, command and flags, tool version, environment read, target platform. A key that misses one is cache poisoning: two results share a key and every later hit ships the wrong one. Only trusted builds write to a shared cache, since anyone who can write can poison what others run, and secrets never enter cached outputs or CI caches, which anyone who can run a job can read. A cache that costs more to restore than to rebuild is removed.
- **Network steps are cached by their command, not by what they fetched,** so pin versions or hashes.
- **Test selection** sees only the dependencies it records: a test that reads a data file, configuration, environment, or reflection target the record misses is skipped when that input changes. Changes to build files, toolchains, or shared configuration select everything, and a full run stays on a schedule and before release. Selection by predicted failure probability misses failures by design: a behavior change in what the suite guarantees (rule 5).
- **Pipelines are incremental only when every step is idempotent**: rerunning a partition overwrites it atomically or merges by a unique, non-null key, never appends. An incremental filter on a timestamp misses rows that arrive late or are updated in place unless a lookback window catches them; a watermark drops data later than its threshold. Either is a behavior change unless the original already did it (rule 5). Record which logic version produced each partition, and reprocess every affected partition, and everything downstream, when the logic or schema changes.
- **Do less work first.** Before making a step faster, ask whether anything reads its output, whether another step already did the work, and whether it can run once instead of per test, per run, or per target. Removing a step or a copy follows "Removing a copy something reads" below.

## Behavior traps

Rewrites that look equivalent but are not; check them alongside `BEHAVIOR-TRAPS.md` ("Removed work" and "Purity and caching" there apply to every skipped or cached step).

- **Outputs must equal a clean full build's.** Byte-identical artifacts, or identical in everything consumers read (for an archive, the member contents and names, not the timestamps inside, if no consumer reads them). An incremental build that differs from a clean build is wrong, however much faster it is.
- **A hidden input ships stale output.** A step skipped because its declared inputs did not change, while an undeclared one did (a header found through an include path, a tool upgraded in place, an environment variable, a file read by a script, a remote resource), produces the old output silently. Remote caches spread the stale result to every machine.
- **Non-hermetic steps.** Steps that embed the current time, build IDs, the host name, absolute paths, network content, or random values, or iterate in an order that varies, produce different bytes on every run. That defeats early cutoff and caching and makes incremental-versus-clean comparison impossible. Fix the source (a fixed timestamp such as `SOURCE_DATE_EPOCH`, sorted file lists, fixed seeds, relative paths) before relying on caching. Nondeterministic steps combined with caches keyed only on the original inputs can also mix results from different runs into one inconsistent build.
- **Removing a copy something reads.** A staged copy, a generated file, or an intermediate output may be read by packaging, deployment, a test, a documentation step, an IDE, or another repository's CI. Search for every reader before removing it; when you cannot rule one out, report it instead of deleting (rule 5).
- **Caches keyed too narrowly.** A key that omits the toolchain version, compiler flags, target platform, or an environment variable returns another configuration's output. A key that omits an input of a data step returns results computed from other data.
- **Test selection skips the failing test.** A selected subset passing does not mean the full suite passes. Keep a full run on a schedule and before release, and select everything when build files, toolchains, or shared configuration change.
- **Pipeline reruns and late data.** A non-idempotent step duplicates rows on retry; an incremental filter on a timestamp misses rows that arrive late or are updated in place; old partitions keep results of old logic.

**Verification.** Compare the incremental result with a clean full build, byte for byte or by what consumers read, in each of these situations: a no-op rebuild; after modifying an input; after adding an input; after deleting an input (a deleted source whose output is never removed is a classic stale artifact); after changing a flag or tool version; and with the cache cold and warm. For pipelines, compare an incremental run with a full recomputation over the same data, including a rerun of the same partition and rows arriving late. Build twice from clean in different directories (or on two machines) and compare outputs to find nondeterminism before trusting a cache.
