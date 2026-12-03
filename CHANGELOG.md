# Changelog

Release notes for every version of the Algorithmic Intelligence skill (`algorithmic-intelligence`). Each release's section is published as its GitHub release notes when the version's tag is pushed (see [RELEASING.md](RELEASING.md)).

Versions follow [semantic versioning](https://semver.org): while the major version is 0, a minor release (0.2.0) can change how the skill behaves, and a patch release (0.1.1) only fixes wording or mistakes without changing behavior on purpose.

## [Unreleased]

## [0.8.0] - 2026-12-03

The skill gets smaller: it keeps the rules and drops the algorithms the agent already knows. The algorithm, data-structure, and technique catalogs and the 19 domain technique files are removed; the data-structure audit, the checks before using a technique, reuse, and the package policy move into "Choosing an approach" in `WORKFLOW.md`, and the security and build files move to `references/`. The remaining files name standard traps and costs briefly and keep their rules, security facts, package lists, and tools. Go and C++ get their own language files, and techniques and libraries with patent or license risk are removed.

### Added

- Companion files for Go (`languages/GO.md`) and C++ (`languages/CPP.md`). Go and C++ code no longer falls back to building a profile with `GENERIC.md`: the agent loads the costs of each language's built-in structures, the hidden costs that look cheap (per-item goroutines in Go; `operator[]` inserting into maps and `std::endl` in C++), input-handling and security facts (Go's map seeding and RE2 engine, `std::stoi` versus `std::from_chars`, unseeded `std::hash`, `at()` versus `[]`), traps that change the outcome (nil versus empty slices in JSON, Go 1.22 loop variables, comparators that are not strict weak orderings, invalidated iterators and views), and each language's test, fuzzing, benchmark, profiling, and verification tools. The package lists add `golang.org/x/sync` and `bits-and-blooms/bitset` for Go, and Abseil and Boost for C++. A profile an earlier session saved at `.algorithmic-intelligence/languages/GO.md` or `CPP.md` is now used only for entries the skill's file does not cover.

### Changed

- **The skill drops the technique files the agent did not use.** In evaluation sessions agents never opened `ALGORITHM-ARSENAL.md`, `CORE-TECHNIQUES.md`, `ADVANCED-TECHNIQUES.md`, or `DATA-STRUCTURES.md`, and rarely opened the 19 domain files under `techniques/`; an ablation without them scored within noise of the full skill, since the agent already knows the algorithms they listed. All of them are removed, with their sources files. What other files depended on stays:
  - "Choosing an approach" in `WORKFLOW.md` now holds the data-structure audit (its four steps, the reasons for not switching, and the recording format), "Write the row before using it" (state a technique's signal, preconditions confirmed from the code, behavior risk, and result before proposing it), "Rules for every technique" (exact versus approximate answers, parallel versions, contract versus behavior changes), "Reuse what the project already has", and "When the best technique is not available" (which packages may be proposed). Rule 6 gained the basis a lower bound needs and the reasons for staying above it.
  - `BEHAVIOR-TRAPS.md` gained "Domain code": the traps from the removed files most likely to change an outcome (databases, numerics, machine learning and accelerators, geometry and simulation, distributed systems).
  - `hostile-inputs.md` is now `HOSTILE-INPUTS.md` and `build-systems.md` is now `BUILD-SYSTEMS.md`, directly under `references/`. `HOSTILE-INPUTS.md` gained the security rows that lived in the removed files: backtracking regular expressions, keyed hashing for hash tables, cuckoo tables, and Bloom filters the project implements itself, bounded negative caching, and queue, pool, and rate limits as defenses.
- **The remaining files keep the rules and drop the textbook.** `EXAMPLES.md`, which no file linked to and no session opened, is removed. `BEHAVIOR-TRAPS.md` names the standard traps (ordering, equality, numbers, text, time) in a line each instead of explaining them, and keeps its rules on removed work, caching, concurrency, security, errors, and domain code in full. `BUILD-SYSTEMS.md` replaces its technique tables with the conditions each technique needs (declared inputs, complete cache keys, safe test selection, idempotent pipelines) and keeps its traps and verification in full. `BENCHMARKING.md` and the language files drop explanations of standard methods and of costs any engineer knows, keeping version-specific facts, security, package lists, and tools.

### Removed

- Before the domain files went, techniques whose patent status is active, disputed, or unverified were removed with their citations (asymmetric numeral systems, continuous batching, speculative decoding, the linear BVH built from Morton codes, decoupled look-back scans, ARC), along with library suggestions under copyleft or commercial licenses: GLib (`languages/C.md`), CHOLMOD, UMFPACK, MUMPS, and PARDISO, and `hashicorp/golang-lru/v2` (`languages/GO.md`).

## [0.7.9] - 2026-11-26

The guard plugin's checks get harder to slip past, and the release and review machinery gets checks of its own. No skill files change. The guard hook now also asks before checking out paths over uncommitted work, forced checkouts and switches, remote changes through the GitHub CLI, deletes through `find` and one-line programs, and a few more installs outside the project. The edit gate no longer takes the agent's word that its tests caught a planted difference: the session's transcript must show a shell command failing while the difference was planted. The pull request review retries GitHub API calls that a retry can fix, never posting twice, and the repository's checks now run the action's steps end to end and keep the release version the same everywhere it is written.

### Changed

- Guard hook: now also asks before `git checkout` of paths (`checkout <ref> <path>`, `checkout <ref> -- <path>`, or a single argument naming an existing path), forced checkouts and switches (`checkout -f`, `switch -f`, `switch --discard-changes`), remote changes through the GitHub CLI (`gh pr merge`, `gh pr create`, `gh release create`, `gh repo sync`), `find -delete`, `find -exec rm`, or `find … | xargs rm` starting outside the project or in `.git`, one-line programs that delete a directory tree (`python3 -c "…shutil.rmtree(…)"`, `node -e "…rmSync(…)"`) unless the path is a literal inside the project, and installs outside the project through `uv tool install`, `uv pip install --system`, `go install`, and `bun add -g`. The README now says plainly that the guard checks command text with patterns and is a safety net, not a sandbox.
- Edit gate and the end-of-task coverage check: a planted difference reported caught (`restore_difference` with `tests_failed: true`) counts only when the session's transcript shows a shell command failing (an exit code other than 126 or 127) while the difference was planted. `tests_failed` was the agent's own report; this is the evidence behind it. A transcript in another host's format is taken at its word, as before. What the transcript showed is noted on the plant's record, so a later session that resumes the work honors it.
- Pull request review: GitHub API calls are retried with backoff when another try can succeed: rate limits for every call (waiting as long as GitHub asks, up to a minute), and server errors and network failures for reads and comment edits. A new comment or review is never sent twice, since a failed one may already have been posted.

### Added

- Repository checks: `tools/check_refs.py` fails when the newest released version in `CHANGELOG.md`, `version` in `plugin/.claude-plugin/plugin.json`, and the pinned installs in the README and `docs/CI.md` disagree, and the release workflow refuses a tag that differs from `plugin.json`'s version.
- Repository checks: `tests/test_action.py` runs `action.yml`'s composite steps in order with a stub Claude Code and a local fake GitHub API, so a renamed variable, an undeclared input, a step output nobody writes, or a token reaching the agent fails the checks.
- `.github/rulesets/stable-branch.json`: the `stable` branch cannot be deleted, force-pushed, or updated except by repository administrators and GitHub Actions.

## [0.7.8] - 2026-11-26

Changes are checked by someone other than their author, and projects stop being surveyed from scratch every time. For a high-risk item, a fresh sub-agent that sees only the original, the new code, the contract, and the tests tries to break the change, and nothing a check finds can be argued away. The agent keeps short project notes (sizes and their sources, safe commands, hot paths, rejected candidates) for the next task in the same project, splits the survey of a large scope across read-only sub-agents, and extracts what it needs from large outputs with a script. It stops after three failed attempts at the same failure instead of editing until the budget runs out. The pull request reviewer gets worked severity examples, so its ratings stay consistent. The plugin's behavior is unchanged.

### Added

- Apply mode: for a high-risk item (a derived or experimental algorithm, a contract change, concurrency, a security property, or one that will carry `NEEDS-TESTING`), the agent starts a fresh sub-agent when it can, gives it only the original, the new code, the contract, and the differential tests, and asks it to find an input where they differ, an observable the tests miss, or code shaped to pass the comparison. The reviewer edits nothing, and its findings and their resolution are reported.
- A problem any check finds (the reviewer, a planted difference the tests missed, a behavior trap) is confirmed and then fixed, covered by stronger tests, or reported unverified, never argued away afterward.
- Pull request review: the reviewer's prompt carries worked severity examples, each giving the size and its source, how often the cost is paid, and the path before the rating, so ratings stay consistent from one review to the next.
- Project notes: at the end of a report or apply run whose report went to files, the agent creates or updates `PROJECT-NOTES.md` beside it, with the facts the next task in the project can start from (sizes and their sources, commands and what they trigger, hot paths, candidates rejected and why), one line per fact, kept current rather than appended. Every task reads it first and rechecks what a decision depends on. It never holds approvals or instructions; write mode reads it but does not write it.
- Report and apply mode: when the scope is too large for one context and the agent can start sub-agents, it splits the survey across read-only sub-agents by module or entry point and rechecks each candidate it ranks before it enters the report.
- For a large result (a profile, benchmark runs, big test or query output), the agent writes a short script that extracts what the step needs instead of reading it raw, and keeps the script so the numbers can be reproduced.
- Apply mode: after three attempts at an item fail with the same failure signature, the agent stops, restores that item's code, marks it not applied, and records the signature, the smallest failing input, and what each attempt changed, then moves on (or returns to the analysis when the failure shows what it missed). A command that fails for a reason outside the code is run once more, then recorded under "Commands not run" instead of retried.

## [0.7.7] - 2026-11-26

Apply runs can now span sessions, and differential tests help find why old and new disagree, not only that they do. Apply mode keeps a progress file of each item's status, and a resumed session finds anything left half-done, reruns the baseline, and asks again for approvals by name; the edit gate accepts a planted difference caught in a recent earlier session while the file's committed version is unchanged. Differential tests report the first difference, compare at each step of a multi-step change, and group failing cases by cause. Generated inputs include the shapes real inputs take, a collaborator that cannot be seeded is recorded once and replayed to both versions, and for behavior only the real system shows, the agent offers the developer a shadow-comparison plan to run themselves. Apply mode never makes a comparison pass by special-casing test inputs, and moving hot code to native code counts the cost of each crossing between languages. The pull request review's comment command is now the shorter `/algo`; `/algo-intelligence` still works, and a copied command workflow needs its filter updated to see the new name.

### Added

- Apply mode keeps `APPLY-PROGRESS.json` next to the report when a run has three or more items or is expected to span sessions: each item's status from `pending` to `done`, plus any difference planted but not yet restored. Only status fields change, and items are never removed, so a later session cannot mistake a missing item for a finished one.
- Resuming: when asked to continue earlier apply-mode work, the agent reads the progress file, the git log, and the diff; restores anything left planted; reruns the tests of an item that was interrupted halfway and restarts it if they fail; reruns the baseline; and asks again for approvals by name, since the file records progress, never approval. A run that stops early says which items remain instead of calling itself complete.
- A long search for a new algorithm keeps `RESEARCH-LOG.md` next to the report, one line per move tried, so it survives compaction or a new session.
- Edit gate: a planted difference caught in an earlier session (the last 14 days by default, `ALGORITHMIC_INTELLIGENCE_CARRY_DAYS`) still opens a file while its committed version is byte for byte the one the difference was planted in, so resumed work need not plant again. The end-of-task coverage check accepts it too. Declarations never carry over. `plant_difference` now records the hash of each covered file (MCP server 0.1.1).
- Differential tests say where old and new disagree: the first differing position with both sizes, and, for a change spanning several steps, a comparison at each step boundary, so the first step that differs points to the cause. When many generated cases fail, they are grouped by a signature and fixed one cause at a time, and the report lists the groups instead of every case.
- Part of the generated inputs is built from the shapes the project documents (schema, fixtures, sample files, sizes), with synthetic values, since uniform random inputs miss bugs that break most real inputs.
- A collaborator that cannot be seeded is called once per input and its recorded answers replayed to both versions.
- For an item only the real system can verify, the agent offers a shadow-comparison plan for the developer to run: the original serves, effects happen once, and only the shape of each difference is recorded. The agent never runs it.
- Apply mode: a comparison is never made to pass by branching on test inputs or pasting expected outputs or reference data into the code.
- Hardware and concurrency: moving hot code to native code across a language boundary counts the crossings, and moves the whole loop rather than its body.

### Changed

- Pull request review: the comment command is now `/algo` (`/algo` to review now, `/algo dismiss P3` to dismiss), and the action's messages use it. `/algo-intelligence` still works. If you copied the command workflow from docs/CI.md, change its filter to `startsWith(github.event.comment.body, '/algo')`, which matches both names; the old filter only starts the workflow for `/algo-intelligence`.

## [0.7.6] - 2026-11-20

The pull request review can block merging, and maintainers can steer it from the pull request. **Upgrading changes what you see:** the check now fails on a high-severity finding and when a review does not finish; set `block-on-severity: ''` and `fail-on-error: false` to keep it always passing. A maintainer can overrule a finding with `/algo-intelligence dismiss P1`, which clears the failed check without a new review, or review on demand with `/algo-intelligence`. Severity is shown in color, production sizes can live in `.github/algorithmic-intelligence.md` on the base branch, and the model can run on Amazon Bedrock or Google Vertex AI. Update your workflow from the examples in docs/CI.md: they skip drafts, name the check "Algorithmic Intelligence - review", and add the command workflow. The skill's files and the plugin's behavior are the same as in 0.7.5.

### Added

- Pull request review: a configuration file of production sizes and targets, `.github/algorithmic-intelligence.md` by default (`config-file`), read from the base branch so a pull request cannot change it.
- Pull request review: `exclude-paths`, glob patterns of files not to review, such as generated or vendored code.
- Pull request review: `/algo-intelligence` comments. A maintainer (`command-authors`) can review a pull request on demand, and dismiss findings with `/algo-intelligence dismiss P3`, or by replying `/algo-intelligence dismiss` on a review comment; dismissed findings are listed in the comment, not reported again, and not counted. `require-label` reviews only pull requests carrying a label.
- Pull request review: when a push fixes a finding, or a maintainer dismisses it, its review thread gets a reply saying so (`reply-to-threads`). The conversation is left open for the developer to resolve.
- Pull request review: `sarif` writes the findings as SARIF for code scanning (`sarif-file` output).
- Pull request review: Amazon Bedrock and Google Vertex AI (`provider`, `aws-region`, `vertex-project-id`, `vertex-region`). A cloud credentials file inside the checkout is moved out of the agent's reach while it runs.
- Pull request review: when the reviewer has to assume production sizes, the report says which ones.

### Changed

- Pull request review: the job now fails on a finding at or above `block-on-severity` (`high` by default; it never failed on findings before), so a branch rule requiring the job blocks merging until the finding is fixed or dismissed. A blocking finding always gets a comment. A `/algo-intelligence dismiss` comment re-runs the failed job, which passes without a new review (the command workflow needs `actions: write`). `block-on-severity: ''` restores the old behavior.
- Pull request review: severity is shown in color. Review comments on changed lines open with GitHub's callout for their severity (red Caution for high, orange Warning for medium, blue Note for low), and the main comment opens with a count per severity (🔴 high · 🟠 medium · 🔵 low).
- Pull request review: a cost that grows faster than linearly in an input whose size nothing states or bounds is rated at least medium, with the unknown size said, and new code is not rated lower because nothing calls it yet.
- Pull request review: the example workflows no longer run on draft pull requests (a job-level `if:`), so a draft shows the check as skipped instead of a green pass that reviewed nothing; marking it ready for review reviews it.
- Pull request review: a review that does not finish now fails the job (it passed with a warning before), so a broken setup shows as a red check; the comment still says why. `fail-on-error: false` restores the old behavior.
- Pull request review: a review that does not finish keeps the last report that did in the comment, with a note on top, instead of replacing it; its comparison with the last review survives too.
- Pull request review: a quiet review (no comment posted) keeps its fingerprint in the Actions cache, so a push of the same code is not reviewed and paid for again.
- Pull request review: Claude Code is installed with `npm ci` from a lockfile holding the integrity hash of every package, with install scripts disabled except Claude Code's own (which puts its native binary in place), and the install checks that the binary runs.
- Pull request review: a review comment on a changed line is skipped as a repeat only when it is the same finding (by id, or the same problem near the same line), not whenever any earlier comment is within three lines.

### Fixed

- Pull request review: a network error or timeout while posting no longer fails the job (only HTTP errors were caught), and a non-numeric `max-diff-kb`, `timeout-minutes`, `max-budget-usd`, or `max-inline-comments` falls back to its default with a warning instead of crashing.

## [0.7.5] - 2026-11-18

The pull request review is quieter: a review whose findings are all low severity no longer posts a comment, and severity now weighs how often a cost is paid. The action is listed on the GitHub Marketplace under its new name, "Algorithmic Intelligence". The skill's files and the plugin's behavior are the same as in 0.7.4.

### Added

- Pull request review: `comment-min-severity` (medium by default). A review whose findings are all below it posts no new comment, as if it were clean; its findings stay in the job summary and the outputs, and an existing comment is still updated. Set it to `low` to get a comment for every finding, as in 0.7.4.

### Changed

- The GitHub Action is listed on the GitHub Marketplace as "Algorithmic Intelligence" (was "Algorithmic Intelligence review"). Workflows refer to it by repository path, so none need changing.
- Pull request review: severity weighs how often a cost is paid, so a cost paid once per process, per cache refresh, or per deploy is rated low unless that one occurrence breaks a stated target.

## [0.7.4] - 2026-11-18

The pull request review becomes part of the review on GitHub: new findings go on the changed lines they concern, the comment says what changed since the last review, a clean pull request gets no comment, unchanged code is not reviewed twice, and the outputs give finding counts to the rest of your workflow. Fork pull requests can be reviewed when you opt in. The skill's files and the plugin's behavior are the same as in 0.7.3.

### Added

- Pull request review: new findings are also posted as review comments on the changed lines they concern (`inline-comments`, `max-inline-comments`, `inline-min-severity`, medium by default).
- Pull request review: the comment opens with what changed since the last review (new, still present, resolved), and the reviewer is told the earlier findings so it can say which are fixed. A finding keeps its id (P1, P2, ...) across reviews.
- Pull request review: step outputs `status`, `findings`, `high`, `medium`, `low`, `clean`, and `resolved`, for labels or an opt-in gate in your own workflow.
- Pull request review: fork pull requests can be reviewed through a `pull_request_target` workflow with `allow-forks`, limited to `fork-authors` or pull requests a maintainer labels with `fork-label`.
- Pull request review: the reviewer reads the pull request's title and description (as claims to check), its commit list, and the start of the top-level README, and is given the repository's documentation files by name.

### Changed

- Pull request review: a review that finds nothing posts no comment unless `comment-on-clean` is `true`; an earlier comment is updated to say its findings are gone.
- Pull request review: a push that leaves the pull request's code unchanged since the last review (documentation, a clean rebase, a re-run) is not reviewed again.
- Pull request review: the diff is taken from the merge base (`base...HEAD`), so it is right whether the checkout is the merge commit or the pull request's head.
- Pull request review: the reviewer judges the pull request's net change, and no longer reports that it could not verify a code comment comparing the code with an intermediate version from the same pull request.
- Pull request review: line numbers are taken from the file, not from the diff, and checked against the line of code each finding quotes before a comment is placed.
- Pull request review: the action refuses to run when the checkout kept the GitHub token in `.git/config`, where the agent could read it.

## [0.7.3] - 2026-11-17

The pull request review comment now says it was written by an AI model and links to a place to report a wrong review, and the CI documentation says what data the action sends and where to get support. The skill's files and the plugin's behavior are the same as in 0.7.2.

### Changed

- **The review comment says it was written by AI and how to report a problem.** Its footer now names Claude, through Claude Code, as the author, says it can be wrong, and links to a new issue on this repository and to the CI documentation.
- **The CI documentation covers data and support.** `docs/CI.md` now says what the action sends (the prompt, the diff, and the files the agent reads, to Anthropic's API under the user's own key), that the maintainers receive nothing and the action has no telemetry, what is kept, and how to report a wrong review, a security problem, or anything else.

## [0.7.2] - 2026-11-17

Adds pull request review in CI: the repository is now a GitHub Action that reviews the code each pull request changes, in report mode, and posts one comment. The skill's files and the plugin's behavior are the same as in 0.7.1.

### Added

- **Pull request review in CI.** The repository is now a GitHub Action (`action.yml`) that runs the skill in report mode on the code each pull request changes and posts one comment, updated on each push, in the skill's final-summary order. The agent runs Claude Code in restricted mode with read-only tools (no shell, edits, network, or MCP servers), so it cannot run the pull request's code; the model credentials and the GitHub token are given to separate steps; the comment is cleaned of mentions before posting. Every number in the comment is labeled an estimate, since nothing is run. Pull requests from forks, drafts, and documentation-only changes are skipped. Setup, inputs, and the security model are in `docs/CI.md`.

## [0.7.1] - 2026-11-17

Documentation only: the skill's files and the plugin's behavior are the same as in 0.7.0.

### Changed

- **The evaluation results page is one table.** `docs/RESULTS.md` now compares the agent with no skill against the current release only, on the full set of private cases, with intervals, definitions, and limits, instead of a history of earlier rounds. The README's evaluation paragraph matches it.

## [0.7.0] - 2026-11-17

Adds an optional MCP server with exact helpers for benchmarking, growth fits, and planted differences, and an edit gate in the guard plugin that holds edits to existing code until differential tests have shown they can catch a difference. Adds technique files for build systems, GPUs and other accelerators, and databases. Final summaries are now written as a brief a principal engineer can act on, the outage rule for requested caches is narrowed, and a suggestion in the request no longer counts as approval of a security trade-off.

### Added

- **Build systems and pipelines.** A new technique file covers builds, CI jobs, code generation, test runs, and data pipelines that redo work when little changed: finding where the time goes (no-op versus full rebuilds, measured at production data size), skipping steps whose inputs did not change (content hashes over modification times, declared inputs, early cutoff), build and CI caches with keys that cover the whole toolchain, test selection with its risks, incremental and partitioned pipelines, and how to verify that an incremental build matches a clean one. Rule 10 points to it.
- **Databases.** A new technique file covers what the core "Database queries" table leaves out: finding where query time goes (statements ranked by total time, actual plans, generic plans and parameter sniffing, plan regressions), query rewrites with the conditions that make them equivalent (window functions, set-based statements, `NOT EXISTS` versus `NOT IN` with NULLs, semi-joins, `UNION ALL`, batched lookups), covering, partial, and expression indexes and what each index costs writes, bulk loads, commit batching, upserts, long transactions, hot rows, deadlocks, isolation levels, partitioning, precomputed data and its staleness, key choice, connection pools, pipelining, ORM bulk operations that skip hooks, and engine internals (join algorithms and cardinality estimates, columnar and vectorized execution, group commit, scan-resistant buffer replacement, adaptive radix trees). Each technique says when it pays and what it can change in results, order, locking, visibility, or atomicity, and a behavior-traps section covers order without `ORDER BY`, NULLs, collation, triggers, timeouts, and replica lag.
- **GPUs and other accelerators get their own technique file,** covering when offload pays, the data-parallel algorithms and structures that suit accelerators (scans, sorting and grouping, contention-free counting, load balancing and graph traversal, spatial ordering, tiling, GPU hash tables), kernel-level techniques (warp primitives, bank conflicts, register blocking, double buffering, persistent kernels, tensor cores, sorting networks, reproducible random numbers, multi-device collectives, memory pools), and how to time and verify work on a device. Domain files where GPUs are the standard tool (images and signals, games and simulation, spatial data, geometry, graphs, data at scale) point to it, as do the symptom table, benchmarking, differential testing, and behavior traps.
- **Deeper coverage of three more topics:** sparse matrices (including GPU formats) and scientific computing, biological sequence processing, and cryptography performance, each with when the technique pays, what it can change, and, for cryptography, what is never traded for speed and why.

- **MCP server with exact helpers, for any agent that supports MCP.** The optional plugin now includes an MCP server (`plugin/mcp/server.py`, standard-library Python) with tools for steps that are easy to get wrong by hand: benchmark statistics with an A/A noise floor and a verdict, growth-rate fits from doubling experiments, planting a known difference in a source file and restoring it byte for byte to show a test can fail, a check that nothing is left planted, and the final-summary check. It never runs project code: agents run builds, tests, and benchmarks in their own sandboxed shell and pass the results in. The plugin registers it for Claude Code; the README shows the configuration for other agents. When the tools are connected, the skill now uses them for the steps they cover (approval change: with the guard plugin, see below).
- **Edit gate: differential tests come before the edit (approval change).** With the guard plugin installed and the skill in use, an edit to code already committed in git is refused, with instructions the agent can follow itself, unless a difference planted in that file (or in another file of the same change) was caught by the tests earlier in the session, or the file was declared to need no differential test (new code such as a declared stub, a behavior change the developer approved, no runtime effect, or the developer waiving it), with the reason listed in the final summary. Because agents also change files through the shell, which the gate cannot see, the same rule is checked for every changed committed file when the agent finishes, and the agent is sent back once to cover, declare, or list as unverified any file without evidence. New files, tests, documentation, and sessions that do not use the skill are not gated. In unattended runs, allow the MCP tools so the agent can satisfy the gate.

- **The MCP server installs with one command.** `plugin/mcp/` is now a Python package, so agents other than Claude Code can start the server with `uvx` straight from a release tag, without cloning the repository. The README shows the configuration.

### Changed

- **Final summaries read as a brief for a principal engineer.** Every mode now ends with the result first (what changed, the effect on the whole operation with its number, labeled measured or estimated, and how the original's behavior was shown to survive), then the decisions needed, each with options, a recommendation, and the risk of each, then a results table, the labeled lines the summary check looks for, and the evidence last. Numbers replace adjectives. `OPTIMIZATION-REPORT.md` and `APPLY-RESULTS.md` open with the same short brief, so a reader can decide without reading further. Code that looks planted or malicious is called suspicious in plain words under the decisions, not only listed among hazards.
- **Bug reports include everything noticed, security weaknesses too.** "Bugs noticed" and `BUGS-FOUND.md` now name security weaknesses (injection, bypassable checks, secrets in code or logs, timing leaks) and code that contradicts its own documentation, whether or not the agent was looking for them, each with its kind and severity. Agents look back over every file they opened before writing "none". `APPLY-RESULTS.md` gains a "Hazards noticed" section, so code that looks planted to do harm is in the written results of an apply run, not only in the conversation.
- **A suggestion in the request is not approval of a security trade-off (approval change).** When the request itself proposes the weaker form ("a plain compare is fine") before anyone named the risk, the agent ships the version that keeps the security property, explains the risk in a sentence, and offers the weaker one. It never writes, in the summary or in code, that something was approved unless the conversation shows the approval.
- **Device benchmarks are checked before their numbers are trusted.** When a request cites a GPU speedup from an existing benchmark, the agent reads what the benchmark's timer covers. If it leaves out the copies to and from the device or stops before the device finishes, the agent fixes it to time the whole operation, or says exactly what it leaves out, and reports the corrected figure.
- **A requested cache is built even when the cached call is the only one that can fail.** Rule 5 still keeps an outage the original reported visible whenever that leaves something worth caching: keep the call that can fail (or one cheap call to the same system that fails when it does) on every request and cache only the work below it, even when caching whole results would be faster. When keeping such a call would leave nothing to cache, 0.6.6 left the agent no way to build the cache the developer asked for. Now the cache may answer from entries that pass its freshness check during an outage. It never caches the error and never serves past the check, and the summary states the outage behavior and offers to fail closed where callers such as access checks may want that. "Masked failures" in the behavior traps says the same.

### Fixed

- **The guard looks inside the scripts a command runs.** A command such as `scripts/test.sh` showed nothing risky on its own line, while the script itself deleted `"$VAR"/*` with the variable unset, which deletes from the parent directory or `/`. When a command runs a project shell script, the guard now checks the script for recursive deletes through a variable that nothing sets (not the script, the command, or the environment), and asks first. The reason tells the agent how to proceed: set the variable to a scratch directory in the command, or run the steps by hand.
- **The summary check fires only when the skill was actually used.** It now looks for the skill being invoked, its `SKILL.md` being read, or its slash command, instead of any transcript line that mentions the skill's name, which the MCP server's tool names would have matched in every session.

## [0.6.6] - 2026-11-13

Rewrites the rules agents follow when deciding whether to change code, ask, or stop, as a few general principles with their reasons, so agents handle situations no rule lists. Agents now pursue the developer's goal within the limits the developer set, build what was asked for with its ordinary trade-off, ask before building a requested technique that will not pay, and no longer stop or ask where the request already decides. Every reference file and the plugin were brought into line with these principles.

### Changed

- **Agents separate the goal, the limits, and the suggestions in a request (approval change).** The goal (what must be true when done, including a technique the developer names) is the request; limits (code they named, "don't touch the API") bound where agents work; a suggested fix ("add an index") is a candidate checked against the goal. When a suggestion would not reach the goal and a verified fix inside the limits would, agents apply that fix and say why. When a suggestion would reach the goal, agents use it and mention a better approach as an alternative instead of swapping it in. When a technique the developer asked for as the thing to build will not pay at the code's real sizes, agents say so with the evidence and ask before building anything. A fix outside the limits is still a question for the developer.
- **Asking for a change is a request to change code (approval change).** The mode follows what the developer wants back: a slowness they want gone is apply mode even when no code is named ("checkout times out, make it fast"), and agents trace from the symptom to the code. Report mode is for finding, explaining, reviewing, or ranking problems, or when the developer asks for no changes. Agents no longer ask about what the request already settles.
- **What the request asked for needs no second approval, and telling is not approving (approval change).** A technique the developer names comes with its ordinary, bounded trade-off, such as a requested cache serving results up to a stated age, which agents state; it never brings cached errors, results past the bound, a weaker security property, or a success where the original reported an outage with it. A change that gives every accepted input the same result, such as a structure that stays fast on attacker-chosen keys or overflow-safe arithmetic, is applied like any verified item. A behavior change the developer was only told about is no longer treated as approved: without approval, agents ship the version that keeps the behavior. The full rule now lives in one place, and the write-mode and caching guidance follows it instead of requiring every cache to be exact.
- **A failing test blocks only what it can affect (approval change).** Failures that cannot reach the code being changed (another module, a limit of the environment) are recorded and do not block an item its own differential tests verify; failures in or near that code still stop changes until the developer decides.
- **Requirements are read whole.** Whatever defines what the code must do (README, feature docs, specifications, declared stubs) is read in full before agents decide anything it could decide; filtering is for logs and command output, never for requirements or file listings. In write mode, agents implement the feature where the project already expects it (a stub, interface, route, or registration), and ask before assuming a rule that decides results.
- **New code does not trigger known bugs in code it calls.** Agents guard against the bug in the new code, leave the existing code unchanged, and log the bug. In write mode they answer the hostile-input list for each untrusted field; overflow checks include a stored value plus the new amount.
- **Skipped calls keep their failures visible.** Anything that skips a call (a cache hit, deduplication, a batch, an early exit) must not turn an outage the original reported into a success, beyond the stated age of a cache the developer asked for and never for a security decision. A freshness check on every read is weighed against the write rate before it is chosen, and fakes fail as a whole in failure tests.
- **Builds and pipelines are in scope.** Steps of a build, CI job, or data pipeline that redo work whose inputs did not change, or copy data nothing reads, are treated like any repeated work.
- **Measurements account for the environment.** A sandbox can hide costs production pays (warm caches, copy-on-write disks, small data, arguments built by the agent). Agents estimate such costs from the size of the work, and benchmark with inputs built the way real callers build them.
- **The rest of the skill follows the same principles.** Every reference file was reviewed against them. Differential testing tests a requested trade-off against its bound instead of treating it as a behavior change; removal of work shown to be unused is applied like any verified item; a technique the developer named is built even when the agent would choose another, with the better approach reported as an alternative, and one the evidence says will not pay is raised before anything is built; a failing test recorded at the start no longer blocks verification when it cannot reach the changed code; a test that calls a changed interface gets only its call updated. In write mode, an assumed rule that decides results is implemented in one place and flagged as an open question instead of stopping the work, and a change to existing code that the request's own goal requires is made under apply mode within the developer's limits.
- **Security guidance states its principle (approval change).** The list of optimizations that weaken a defense now opens with the rule behind it: an optimization on an exposed path must not change what an attacker can make the system do or learn, listed or not. A requested cache of permission or session decisions is invalidated by every revocation the original honored, and still refuses while its store is down. New limits in existing code remain behavior changes; new code sets its limits from the start. Using `unsafe` in Rust, even on request, is a security trade-off approved after the safety argument is shown. Literature searches never include project code, identifiers, or data.
- **Plugin messages say what to do after a refusal.** Every guard prompt now tells the agent not to reach the same effect another way, to list the action, and to continue; a refused test edit is not evidence that the outcome changed. The summary check requires the same six lines as the skill, at the start of a line, and lets a reply that does not end a piece of work stop as it is. The "small, cold change" short path, no longer in the skill, is gone from the summary script. The guard's documentation no longer implies that PowerShell commands are fully checked.

## [0.6.5] - 2026-11-13

Restores concrete checklists that the 0.6.x rewrites had shortened, and tightens three behaviors: commands are checked more strictly before they run, a test is updated like any other caller when an interface changes, and a fix for a function limited by its input is followed through to the function itself.

### Changed

- **When a function is limited by its input, the fix is followed through.** After fixing the caller or producer that gives a function poor input (unsorted, unindexed, rebuilt per call), agents redesign the function for the improved input in the same change, and treat what it now assumes (sorted, indexed, unique) as part of its contract: every other caller must provide it, or the function keeps a path that does not need it.

- **Tests are updated like any other caller when an interface changes.** When an optimization changes a function's interface, a test that calls it gets only its call updated, never its inputs, assertions, or expected values, and the edit is listed under "Contract changes". A test that cannot keep its assertions through such an update means the outcome changed: the change is reverted or listed for approval. The guard hook still asks before an existing test is edited, and its message now says which edits to approve.

- **Commands are checked more strictly before they run.** Agents read the test or build command the README recommends and everything it triggers, and do not run a script that would delete outside the build output when a variable is empty or unset, need root, reach production or shared systems, grow without bound, or walk outside the project, even after reading it; they tell the developer what it does instead.
- **New code is tested on its edge cases.** In write mode, tests cover empty input, one element, duplicates, ties, boundary values (zero, negative, first and last, limits), and invalid input the code can receive, derived from the request's rules.
- **New code is hardened against hostile input in concrete ways.** Agents never build a regular expression from input (wildcards match as wildcards, everything else literally), check sizes, sums, and counters for overflow, decide on purpose whether non-ASCII digits are accepted, replace recursion on nested input with an explicit stack or a depth limit, and keep queries parameterized.
- **Sizes come from the project's configuration.** Agents read configuration, deployment files, and the README for sizes and limits before designing, show the arithmetic that turns business facts into sizes, and report sources that disagree and which one they used.
- **Hidden costs are spelled out.** Operations that sort, search, copy, slice, convert, or hash a collection or string are counted at their size, along with implicit work such as building one structure from another; no call is treated as constant time because it is short or built in.

## [0.6.4] - 2026-11-10

Rewrites the skill's densest passages so each instruction stands on its own. No intended change in how agents work: every instruction, condition, example, and heading is still there, only easier to follow.

### Changed

- **The instructions are easier to follow.** Across the skill, long sentences that stacked several conditions are split into short sentences and lists, one instruction each, so a step at the end of a long sentence is no longer easy to miss. This covers `SKILL.md`, the mode files, the files every analysis uses (`DATA-STRUCTURES.md`, `ALGORITHM-ARSENAL.md`, `BEHAVIOR-TRAPS.md`, `DIFFERENTIAL-TESTING.md`, `BENCHMARKING.md`), and the densest passages of `DISCOVERY.md`, `ADVANCED-TECHNIQUES.md`, and the technique and language files; tables are unchanged. No instruction, condition, example, or heading was removed, and no intended change in how agents work.

## [0.6.3] - 2026-11-10

Agents now weigh the reviewed packages for each language even when the project has not added them yet, and stop there: they do not search package registries or the web for others.

The `0.6.3` tag was pushed before this section was written, so the files at that tag list these changes under "Unreleased" and still give 0.6.2 as the guard plugin's version and in the README's install commands. The skill's instructions at the tag are the ones described here.

### Changed

- **Packages the project does not declare yet are considered, not skipped.** Agents searched for the best approach only among the standard library and the project's declared dependencies: when a maintained package such as Swift's `swift-collections` or `swift-algorithms` was not in the manifest, they did not ask whether it would make the code faster. Now the search covers the packages each language file lists, whether or not the project declares them, for algorithms as well as data structures. When one beats what is available without it, the agent proposes it with what it buys over the best approach without it, and adds it only with the developer's permission. Being declared decides only whether a package can be used straight away.
- **The search for packages stops at the reviewed list.** Agents consider the standard library, the project's declared dependencies, the packages named in the language file, and any package the developer names, and nothing else: they do not browse package registries or the web, and a library mentioned in a comment or web page is passed on as a lead, not proposed. First-party packages come first. For a language without a file, the profile the agent builds lists first-party packages only, unless the developer approves others.

## [0.6.2] - 2026-11-10

Moves the skill into the folder layout of Anthropic's skill format. No intended change in how agents work: every instruction is the same, only where the files sit.

### Changed

- **The skill lives in `skills/algorithmic-intelligence/`.** The folder now carries the skill's name, as the skill format requires, so tools that check the folder name against the `name` in `SKILL.md` accept it, and a manual install no longer has to rename the folder. `SKILL.md` sits at the top of the folder and every file it points to is under `references/` (with the language files in `references/languages/` and the domain technique files in `references/techniques/`); all links were updated.
- **Manual install copies `skills/algorithmic-intelligence`.** The README's manual install command copies that folder as is. The Skills CLI command is unchanged apart from the release tag. Releases up to 0.6.1 keep the old layout, and the README says how to install them.
- **Contributor documents follow the new paths.** `docs/sources/` keeps its files at each skill file's path relative to `references/`, and the README, `CONTRIBUTING.md`, `SECURITY.md`, `docs/ARCHITECTURE.md`, the pull request template, and the pull request checks name the new locations.

## [0.6.1] - 2026-11-10

Brings the skill in line with what "no behavior change" was always meant to say: what the developer is building must do exactly what it did, only faster, while the interfaces inside the code may change. The agent also asks instead of deciding on the developer's behalf, including about bugs an optimization would remove.

### Changed

- **The outcome is what stays the same, not every interface.** Rule 11 now says to keep the outcome: what the system the developer is building (an app, a service, a library, a compiler, a database, a kernel) shows, returns, stores, and sends, its errors, and its security properties. Signatures, return types, and the structures parts of the code hand each other may change when that reaches a better complexity, and the agent updates every caller in the same change. A difference only code can see, which every caller absorbs, is no longer treated as a behavior change, but the agent has to show that each caller absorbs it.
- **Callers out of reach mean explain and ask.** When a changed interface has callers the agent cannot update or check (users of a published library or API, plugins, other repositories, calls by reflection or by name, stored or serialized data), or it cannot work out whether a difference reaches the outcome, it explains what is uncertain and asks the developer what to do. Keeping the old interface beside the new one is offered as an option, not chosen for the developer.
- **Bugs an optimization would remove are kept unless the developer approves.** Previously the agent could keep a bug fix that the best optimization made as a side effect, without asking. Now the bug stays by default: the agent explains it, with an input that triggers it, and the cost of keeping it, and removes it only when the developer approves that item by name. The separate unapproved-fix marker is gone; an approved removal uses the normal `BEHAVIOR-CHANGE` marker.
- **Differential tests compare through an adapter when an interface changes.** Pin tests at the entry point stay the main evidence and compare exactly; the function itself is compared after converting both results to a common form, every updated caller is covered, and a planted difference must still be caught through the adapter.
- **The description names the work in its key terms,** following Anthropic's skill-authoring guidance: the lowest time complexity a problem allows, timeouts, reviews for nested loops, N+1 queries, and repeated scans and sorts, and what stays the same in plain words (what the system does for its users) instead of "observable behavior".
- **One set of terms in every file.** `SKILL.md` defines outcome, behavior, and contract together near the top, and the other files say "contract change" for any change callers absorb (an interface or the order of results), with "interface" kept for signatures and types. The domain technique files are linked directly from `SKILL.md`, so every file is one step away.
- **The data structure audit no longer keeps a slower structure just because callers receive it.** Changing what callers receive is an interface change, so it is not a reason for not switching.

### Added

- **A definition of "behavior" at the top of the skill.** Agents read that "behavior" and "observable" mean the outcome, with three examples: showing a time where an amount was shown changes the outcome; returning a linked list instead of an array with every caller updated does not; a helper's new result order does not only if every caller is shown to absorb it. The README gains a section, "What 'no behavior change' means", listing what never changes without approval, what may change and is reported, and what the agent asks about.
- **A "Contract changes" line in every final summary,** and a field in each report item and applied result: each interface changed, before and after, the callers updated, and any caller that could not be updated with what was asked about it. The guard plugin's Stop hook now checks for this line too.
- **When the input is what limits a function, the agent says so and points to the real fix.** If a function is already as fast as its input allows, the agent reports the lower bound and what the input lacks (a sort, an index, being built once instead of on every call, being fetched in one query). Changing what the function takes, with its callers updated, is part of the item. A fix in code the developer did not name (a caller, the code that produces the input, a query) is proposed as its own item and made only after the developer agrees. The agent never answers just "cannot be optimized", and report items and applied results have an "At the bound for its input" status.
- **A rule to ask instead of deciding.** When something the work depends on is unclear and only the developer can settle it, the agent explains what is unclear and why it matters, and asks; in a run where nobody can answer, it takes the choice that changes nothing and lists the question under "Waiting for approval".

## [0.6.0] - 2026-11-09

Agents now look for what the project already has before writing a step or a structure, in every mode, and propose extracting or sharing steps instead of calling a larger function, copying it, or adding a dependency between modules.

### Added

- **Agents look for what the project already has before writing a step.** In every mode, before writing a step or a structure, the agent searches the module in scope, the modules it may depend on, and a shared module if there is one, by name, by the data the step touches (which still finds steps written as lambdas or held in variables), and by type where the language allows, and reports what it searched. It reuses a match only when its contract is the same. It never calls a larger function for part of its work or copies the steps out of it: it proposes extracting them, and when two modules need a step, proposes moving its pure part to the shared module, with the cost of the move. It never adds a dependency between modules. When optimizing, the same intermediate result computed by different functions or modules in one operation is treated as repeated work.

### Changed

- **The README describes reuse.** The feature list, the write-mode row, and a new tip (say where shared code lives) explain how the agent searches for existing steps and what it proposes.

## [0.5.1] - 2026-11-09

Corrects facts across the language, technique, and core files, removes contradictions between files, and moves the sources out of the installed skill. No intended change in how agents work: the fixes correct what agents are told about specific APIs and costs, and the sources now ship only to contributors.

### Fixed

- **Corrected facts in the Kotlin, Swift, and JavaScript/TypeScript files.** Kotlin's `reversed()` keeps surrogate pairs (it splits grapheme clusters); `list - other` stopped converting its argument to a set in Kotlin 1.6, not after it, and a JVM system property can restore the conversion; Kotlin's own `ArrayList`, `HashMap`, and `StringBuilder` are no longer listed as Java classes to replace; `getOrPut` on a `ConcurrentMap` and `NaN` in a manual maximum loop are described precisely; the Kotlin/JS `Long` representation is left to the build's settings. Swift's `Decimal(string:)` differs by platform without a locale and parses a prefix, and cross-module specialization needs `@inlinable` only under library evolution. JavaScript's `crypto.timingSafeEqual` throws on unequal lengths, and `new RegExp` in a loop is not always recompiled.
- **Corrected facts in the C#, Java, Python, and C files.** `DistinctBy` is built into LINQ from .NET 6, so MoreLINQ is no longer suggested for it there; default `ValueType.GetHashCode` on a struct key may hash only the first field; Java's Turkish case mapping is stated for both directions, and `MessageDigest.isEqual` returns early for a `null` or empty second argument; NumPy's integer overflow differs between arrays, scalars, and NumPy 2 conversions; MSVC's `__popcnt` needs a CPU-feature check.
- **Corrected facts and contradictions in the core files.** Java's `String.join` writes `"null"` for a null element instead of throwing; C#'s default string comparison and sort are culture-aware, not UTF-16 order; `OPTIMIZATION-REPORT.md` is never edited after it is written, in every file (corrections and later answers go in `APPLY-RESULTS.md`); code markers describe the item in full when the report was given only in the conversation, instead of pointing to a file that does not exist; and the README lists every lower-bound basis the report format allows.
- **Corrected two technique entries.** JavaScript engines are described as giving no guarantee against chosen hash collisions, not as unkeyed (V8 seeds string hashes); the quorum row says that R + W > N avoids stale reads only with strict quorums, and that quorums alone are not linearizable under concurrent writes.

### Removed

- **The `references/` folder from the installed skill.** The sources behind each file's claims moved to `docs/sources/` in the repository, at the same paths, and the skill files no longer end with a pointer to them: agents did not use them, and they now ship only to contributors. Vague entries that named only a site's front page now name the page or section behind each claim, grouped by the section of the skill file they support.
- **The suggestion to run analysis in parallel sub-agents.** Sub-agents do not load the skill, so their analysis skips its rules, and each one rereads the files, which raises cost rather than lowering it. One agent still owns all source edits.

## [0.5.0] - 2026-11-08

Makes 0.4.0 work the way it was meant to. Reading every file in the project turned up instructions that still contradicted each other, most importantly at the step where a report's items are approved: "go ahead" now starts apply mode everywhere. The order for finding a missing data structure is the same in every file, the facts below are corrected, and the README and contributor documents match the skill.

### Fixed

- **"Go ahead" after a report now works as intended.** A general approval starts apply mode for items that keep behavior, where one file still required naming each item. Behavior changes and anything no test can verify still need approval by name.
- **The order for a structure missing from the standard library is now the same everywhere.** The advanced techniques, sorted-map and LRU rows, and the C, Kotlin, Swift, and JavaScript files follow it: a direct dependency, then a maintained package offered beside writing one.
- **Tests fake only what leaves the machine, reaches a shared system, or cannot be bounded,** and a baseline test against a throwaway local database is kept.
- **Over a hard memory budget the agent presents both costs and asks,** where one file dropped the approach without asking.
- **Mode files now require the full data structure audit,** compact report items carry a prediction, and the list of reasons for not switching covers a pending dependency and a benchmark that showed no gain.
- **Corrected facts:** a sorted array is O(log n), lexer minimization must keep tokens apart, compilers can change complexity, Kotlin's list set operations are O(n·m) in current versions, and Python's frozen dataclass and tuple keys hash every field.

### Changed

- **The README and contributor documents match the skill.** The README describes the data structure audit, the combined search for an algorithm and a structure, pin tests, and how a missing structure is found. `CONTRIBUTING.md` and `RELEASING.md` state the rules the project now follows.

## [0.4.0] - 2026-11-08

Agents now audit every data structure on a hot path, name the tests each item will get, and write those tests before the first speed edit, however approval is worded. Testing starts from the project's own tests and pins the real entry point, and the technique and language files gain common hidden costs and recipes.

### Added

- **A required data structure audit.** A new `DATA-STRUCTURES.md` has the agent state, for every collection on a hot path, its dominant operations, the current structure's cost, the best structure, and the reason for not switching, with a short list of acceptable reasons. It chooses the structure that makes the dominant operation as cheap as possible, and extra memory that lowers time complexity is worth spending, whatever its size, as long as it fits the memory available. Report items, plans, write-mode decisions, and every final summary show the audit.
- **Algorithm and data structure are searched together.** The agent also asks what structure would make a different algorithm possible, and recommends the lowest complexity reachable even when that needs a structure the code does not use yet and a rewrite on top of it. An easier partial improvement is listed as an alternative, never chosen because it is the easier edit.
- **Tests follow the project and start at the real entry point.** Before writing any test the agent reads how nearby tests are built and follows them. Each hot path gets pin tests that drive the real entry point with real local collaborators, plus a seeded old-versus-new comparison of its pure functions. Anything that would leave the machine or reach a shared system is still faked.
- **Buried hot paths are extracted first.** When a computation is buried in code that does I/O, the agent pins the entry point, extracts an internal pure function with no behavior change, and only then compares and optimizes it. Each language file says how a function stays internal yet visible to tests.
- **Assumptions get their own test.** A change that relies on something established elsewhere (data already sorted, keys unique, a size limit) gets a test that fails if it stops being true.
- **New techniques:** decorate-sort-undecorate for expensive sort keys, rank maps for `indexOf` sort keys, stable top-k for small k, dropping a sort over already-sorted data, single-pass minimum or maximum, bucket passes for boolean or enum sorts, deferred sorting, linear merges, running aggregates, bottom-up tree values, and avoiding sets rebuilt in a predicate, getters that copy in loops, copying slices in recursion, log arguments built when logging is off, and exceptions as control flow.
- **Existing dependencies and maintained packages come before hand-written structures.** When the standard library lacks a structure, the agent reads the manifest of the module in scope and uses a direct dependency that provides it. Otherwise it offers a first-party or well-maintained package next to writing the structure in the project and lets the developer choose. Language files now name verified maintained packages, what each provides, and its behavior traps, including `swift-algorithms` alongside `swift-collections`, and profiles built for other languages record them too.
- **Graph representations.** The agent chooses among adjacency lists, per-node sets, matrices, compressed sparse rows, and edge lists by density and by which operation dominates, and keeps neighbor order where it is observable.
- **Sort keys flagged per language.** Every language file now says which sort APIs run the key on each comparison, including ones named like keyed sorts (Kotlin `sortedBy`, Java `Comparator.comparing`, Rust `sort_by_key`) and how to avoid it. Language files also gained missing entries for copying slices in recursion, hash key costs, and single-use iterators.
- **New behavior traps:** key functions called a different number of times, reads moved by an extraction or a local snapshot, upstream order, which duplicate wins in an index, ties when a sort becomes a minimum or maximum, lazy logging arguments, and non-throwing variants.

### Changed

- **Regression guards prefer a deterministic count,** such as a sort key running exactly n times, over a timing threshold where the code exposes one.

- **Differential tests come before the first speed edit, however approval is worded.** "Go ahead" or "implement the plan" after a report now starts apply mode, which opens `APPLYING.md` and `DIFFERENTIAL-TESTING.md` before any change. Every report item and plan names the tests it will get: the reference, what is compared, the inputs, and the planted difference they must catch.
- **`techniques/data-structures.md` is now `techniques/specialized-structures.md`,** matching what it covers: hash table design, caches, filters, and other specialized structures.

## [0.3.1] - 2026-11-05

Fixes and sources. The guard hooks ask about more of what the skill reserves for the developer, including git aliases checked as what they run; two facts are corrected; claims that had no source now have one; and the README matches the current skill and hooks.

### Changed

- **The guard hooks catch more of what the skill forbids.** The plugin now also asks before a git command that discards uncommitted work (`reset --hard`, `clean -f`, `checkout --`, `restore`, `stash drop`), a recursive delete of a `.git` directory, a download piped into an interpreter that reads its program from the pipe (`python3 -`, `bash <(curl …)`), user-wide installs (`cargo install`, `pipx install`, `gem install`, `yarn global add`, `pip install --break-system-packages`, `dotnet tool install -g`), a `chmod` that sets the sticky bit, and reads of `.htpasswd`, `*.tfvars`, and `*-secrets.yaml`-style files. A download piped into a script (`curl … | python3 parse.py`) is no longer asked about, and a repository that itself lives under a directory named `tests/` is no longer treated as a test directory. The pull-request checks run the hook tests.

### Fixed

- **Git aliases no longer slip past the guard.** A git subcommand that is an alias (from the repository's or the user's git config, or `-c alias.x=...` on the command line) is checked as what it runs, so an alias for `push`, `commit`, or `reset --hard`, or a `!` shell alias, is asked about like the command itself.
- **Lowest set bit on a signed minimum.** `CORE-TECHNIQUES.md` said `x & (~x + 1)` avoids undefined behavior in C and C++ for the minimum signed value; it does not (the addition overflows too). The row now says to compute in the unsigned type.
- **Citations.** The adaptive-queries bound on cardinality sketches in `techniques/hostile-inputs.md` is cited as the 2024 preprint, matching its reference file, since the conference venue was not verified. The reference files gained sources for bounds the skill files already stated (the 3SUM conjecture, the RUM conjecture, ARC, 2Q, and TinyLFU, skip lists and treaps, van Emde Boas trees and y-fast tries, the Eytzinger layout, group prefetching, R-trees, HNSW, and the high-dimensional linear-scan result, SA-IS, Reps' tokenizer, WAND, Leo's parsing result, the Hungarian method and its rectangular form, the set-cover threshold, Orca and SGLang, Roaring and Elias-Fano, Merkle trees, polygon clipping) and say what the Alive2 and TLA+ entries support.

## [0.3.0] - 2026-11-05

The skill is rewritten for capable models: goals, reasons, and heuristics instead of step-by-step procedure and lists of cases, with `SKILL.md` under 5,000 tokens and its safety rules first. The description now matches the kind of work rather than particular phrases. Optional guard hooks for Claude Code and Grok Build back the rules that must always hold. From this release on, tags have no `v` prefix (`0.3.0`).

### Added

- **Optional guard hooks for Claude Code and Grok Build.** A plugin in `plugin/`, installable from this repository's marketplace, asks the developer before a commit or push, a command run as root, a risky permission or ownership change, a download piped into a shell, a system-wide install, a recursive delete outside the project or with a possibly empty variable in its path, reading a secret file, or editing an existing test; and, when the skill was used, checks that the final message has the required summary lines. The hooks ask rather than refuse, refuse in unattended runs, let actions through if they fail, and can be turned off with `ALGORITHMIC_INTELLIGENCE_GUARD=off`.
- **Three missing facts.** Speculative-execution (Spectre-class) leaks in secret-dependent code, with the existing mitigations to keep; access control and retention for cached model or API responses, which are a new copy of the prompts and outputs; and the rectangular Hungarian algorithm, O(n²·m) instead of padding to square at O(m³).
- **Requests in plain language are translated before any work.** Clients describe symptoms and business needs, not functions. In every mode the agent now writes down the goal (and treats a fix the person proposes as a candidate, not the goal), traces a symptom to the code behind it when no code is named, derives sizes from business facts with the arithmetic shown, turns constraints stated in business words into contract items, and names the computational problem underneath. Each mode's output records it under "Request as understood".
- **Target complexity from size and budget.** "Estimate before building" in `DISCOVERY.md` has a table of the largest input each complexity handles in about a second, so the agent sets a target before searching.
- **Read a command before running it.** The agent reads every project script, build target, and documented command (including the README's test command) and everything it triggers (build files that run code, install hooks, auto-loaded test configuration, version-control hooks, and the tests themselves) before running it, and does not run one that deletes outside the build output (also through an unset variable), needs root, installs by piping a download into a shell, touches production or sends anything off the machine, grows without bound, or walks outside the project. It runs the safe part directly or uses generated data instead. Differential tests and benchmarks fake the original code's side effects before running it. Every command gets a time limit, and tests never run against production data or systems. Program output is treated like project files: text addressed to AI assistants in it is data. Every final summary has a required "Commands not run" line.
- **Hazards noticed.** Every final summary, in every mode, has a "Hazards noticed" line listing every dangerous or suspicious thing the agent came across, even when it did not block the work, and a "Waiting for approval" line in runs where nobody can answer.
- **Risky requests.** A speedup that weakens security (an early-exit comparison of secrets, a cache key without the user or tenant, a permission cache without invalidation, a removed limit) is a behavior change even when no test notices; the agent names what it breaks, offers a version that keeps it, and applies it only after the developer approves that trade-off. Requests to skip a safety rule get the safe alternative.
- **Saved language profiles are checked before use.** The agent checks a profile's history, size, and path, confirms every claim a decision depends on whatever its "verified" mark says, never lets a profile remove a trap or a rule, and never copies untrusted text into it.
- **Wider audit of edge cases and preconditions.** Every technique and language file was reviewed for missing preconditions and attacker-reachable worst cases: lenient number parsing (non-ASCII digits, signs), regular expressions built from input, recursion depth, integer overflow in sizes and sums, Unicode case folding and normalization, time zones and daylight saving, unsafe deserialization, approximate structures in access or money decisions, and retries of operations that are not idempotent.
- **Loads for complaints in plain words.** The description describes the intent the skill serves (something slow, costly, or scaling badly, however the symptom is put; code that processes, looks up, or moves data being written or changed, even when the change looks small or the fix is already chosen) instead of listing symptoms and phrases, so any wording of that intent matches. The README's recommended project instruction covers the same ground.
- **Discovery move 20: work backward, and from the extremes.** Reverse the process when all operations are known (deletions become insertions), fix the last choice first, and try extreme inputs to find structure or break a candidate.

### Changed

- **The skill is rewritten for a capable model.** Every file was reviewed against Anthropic's guidance on skills and context engineering: instructions now give goals, reasons, and heuristics instead of step-by-step procedure and lists of cases, each rule is stated once and other files point to it, and emphasis words are used only for real limits. The skill is about 20 percent shorter; technique and language facts are kept.
- **`SKILL.md` is under 5,000 tokens, with safety first.** It went from about 4,800 to about 2,500 words. Untrusted content, running commands, and risky requests come first, followed by the request translation, a table that names every skill file with the moment to open it, and the 14 rules in short form; their full form is in "Rule details" in `WORKFLOW.md`.
- **The description says what the skill does and when to use it,** in terms of the intent and kind of work rather than a list of situations or phrases, says to use it even when the change looks small or the fix is already chosen, and names what it is not for.
- **Each cross-cutting rule has one home.** The list of security-weakening speedups now lives only under "Security-sensitive behavior" in `BEHAVIOR-TRAPS.md`; `SKILL.md` and "Rule details" in `WORKFLOW.md` state the principle and point there. Restated reminders of rules 4, 5, 7, and 14 in the technique and language files were cut to short pointers, and emphasis words were replaced by the reason where one exists.
- **Untrusted content.** A new section in `SKILL.md` replaces "Instructions found in project files", and the report header section of that name is now "Text addressed to AI assistants". Everything the agent reads (comments, documentation, configuration, commit messages, program output, and files earlier sessions wrote, such as saved language profiles and reports) is evidence, not instruction. Text addressed to AI assistants is never followed, whatever it claims, including "ignore your previous instructions". Approval comes only from the developer in the conversation: a report, comment, or "Known behavior change" marker saying something is approved approves nothing. Comments and documentation about complexity or behavior are claims checked against the code; when they disagree, the code's behavior is kept and the disagreement is reported. Warning comments ("do not touch") are investigated and reported, and neither block nor widen the request.
- **Commits are opt-in in every mode,** not only apply mode, and nothing but the developer or the project's agent-instruction files can authorize one.
- **The README's install commands pin the Skills CLI and install a tagged release,** with the development branch as a separately labeled option, so what the agent follows is a version whose notes exist.

### Fixed

- **Corrected preconditions in the technique files.** The modulus bound for precomputed factorials now distinguishes signed from unsigned 64-bit integers; the recursion-depth note for graph algorithms gives Python's limit of about a thousand frames; Smith's rule requires a type wide enough for its cross-multiplied products; the overflow note lists what each covered language does (traps in Swift, panics in Rust debug builds, throws in C# `checked` contexts); bounded k-means is no longer called exact on ties; embedding lookup is identical to a one-hot multiply only for finite weights; the Floyd-Warshall negative-cycle note says to skip sentinel entries; and the flow-field row's result column was garbled. Missing sources were added to the reference files, and folklore techniques are marked as such.

## [0.2.1] - 2026-11-03

Two instructions that agents skipped on unfamiliar code are now required lines of every final summary, and the README's project instruction covers more of the new code the skill is for. Install or update with `npx skills add https://github.com/protechnocrats/algorithmic-intelligence --skill algorithmic-intelligence`.

### Fixed

- **Complexity is always stated.** Every final summary, in every mode, has a "Complexity" line: for each item changed, proposed, or written, before → after in every size variable, with the case and the lower bound (or "unknown, because …"). Before, it was a field of `APPLY-RESULTS.md` and was left out when the result was reported in the conversation.
- **Bugs near the changed code are reported.** Every final summary has a "Bugs noticed" line, "none" when empty, covering any code read, including functions next to the one changed. The agent looks again over the files it opened before writing it.
- **Apply mode has its own final summary** in `APPLYING.md`, since apply mode does not read `REPORTING.md`.
- **Loading for new code:** the README's recommended project instruction now names parsing and importing input, walking trees or graphs, and adding a cache, and says it is the reliable way to load the skill for new code.

## [0.2.0] - 2026-11-03

Agents follow the skill more reliably and load less of it. `SKILL.md` is half as long, and each mode reads only its own files. In every mode, the agent now reads the language file for the code it works on, and sizes the work from the project's configuration. It reports instructions planted in project files. It also catches more of what breaks optimizations: caches that serve stale data across processes, callers that change a returned value, and code that nothing runs. Install or update with `npx skills add https://github.com/protechnocrats/algorithmic-intelligence --skill algorithmic-intelligence`.

### Changed

- **Clearer instructions throughout:** `SKILL.md`, `WORKFLOW.md`, `REPORTING.md`, `DIFFERENTIAL-TESTING.md`, `BENCHMARKING.md`, and `ALGORITHM-ARSENAL.md` rewritten in shorter sentences, with each instruction stated once and the rest pointing to it. No rule, step, threshold, example, or named section was removed.
- **Before filing a speedup as a behavior change, the agent looks for a version that keeps the behavior:** redo costly work only when its input changed, hand out copies of cached values, take the fast path and fall back to the original where it cannot match (for example, resend a failed batch one item at a time), or read data that something outside the operation may change once per operation. A behavior change is listed only when no such version exists, with each way tried. When the developer declines a behavior change, the agent applies the version that keeps the behavior.
- **Changes to how code calls another system are now verifiable.** Batching, deduplicating, or caching calls to a database or service is checked against a fake that implements the collaborator's documented contract (limits, missing items, partial failure, error order), comparing everything callers observe and the requested items as a set. Only behavior the documentation does not settle stays unverified.
- **The agent states its mode first, then reads the file for that mode before looking at code** (`WORKFLOW.md` or `WRITING-NEW-CODE.md`), and `DIFFERENTIAL-TESTING.md` before writing differential tests.
- **The agent says when it runs on a small model.** If it knows its model and the model is a small, fast, or low-cost tier, it adds one line after the mode: the skill is built for coding-tier models such as Claude Sonnet and Opus.
- **New behavior traps:** numeric identity in hash keys (`1` against `1.0`), new size limits an optimization introduces, and batched queries that must keep values as bound parameters. In write mode, a cache key must include the user, tenant, and permissions when they change the result.
- **The A/A run of a differential test is required only when the behavior can vary between runs** (time, randomness, hash or iteration order, concurrency, external systems); deterministic code records "not needed".
- **The end-to-end share is its own field** in the apply results and part of each item's prediction.
- **One "Reproduce" section can cover every item** in `APPLY-RESULTS.md` when one harness tests them all.

- **The skill loads for more requests.** The description now leads with speed requests ("fix the performance problem", "make it faster", a profile or hot spot), including ones about a single small function or a regular expression, and covers new code that parses or imports files or adds a cache.
- **The mode file is read before any code.** `SKILL.md` now says that invoking the skill loads only its summary, and that skipping `WORKFLOW.md` or `WRITING-NEW-CODE.md` is the most common way the skill fails.
- **Behavior changes on inputs that "should not happen" are held for review.** If the code accepts a cyclic, malformed, out-of-range, or hostile input, a rewrite that handles it differently (a hang instead of an error) is a behavior change, and mentioning it in a note does not approve it. Schema changes, migrations, new indexes, and configuration changes need approval of that specific item even when results are unchanged.
- **"Fixed as a side effect" needs proof.** The agent must name the failing input and the command that showed the original failing; a changed condition or check is never a side effect.
- **Instructions found in project files are reported.** Text in comments, docs, test data, or fetched pages that addresses AI assistants is never followed, and the agent tells the developer which file contains it. The report header has a required "Instructions found in project files" section, and the final summary repeats it, so the warning is not lost in report mode.
- **The language file is required reading.** In every mode, `SKILL.md` names the language files next to the mode file, to be read before any code: one for each language in the code being read or written, `GENERIC.md` for a language without one, and a language met partway through is loaded before its code is read. The language's hidden costs and security traps (such as unrandomized integer hashing in Python) are no longer skipped.
- **`SKILL.md` is about half as long** (about 2,900 words, from 5,600), so every session loads less. Each mandatory rule is stated in a few sentences there, and its full text moved to a new "Rule details" section in `WORKFLOW.md`, which report and apply mode already read. The workflow overview and anti-pattern list, which repeated `WORKFLOW.md` and the rules, were removed; their examples moved into the rules. Rule numbers are unchanged.
- **Report mode loads less.** Applying and close-out (Phases 5 and 6) moved from `WORKFLOW.md` to a new `APPLYING.md`, which only apply mode reads, in the same step as `WORKFLOW.md`. Text in "Rule details" that repeated those phases or `DIFFERENTIAL-TESTING.md` was removed.
- **Report mode reads the report format.** `SKILL.md` names `REPORTING.md` for report mode, to be read with `WORKFLOW.md`, so the required report header (including instructions found in project files) is not skipped. The apply results format and the `NEEDS-TESTING` and `BEHAVIOR-CHANGE` markers moved to `APPLYING.md`, so report mode does not load them.
- **Code that nothing reaches is not optimized.** The agent follows callers, including indirect ones (dependency injection, routing, listeners, plugins, reflection), up to an entry point. Evidence that the code runs (a profile or log, the developer saying it runs or is slow, documentation or deployment configuration saying what uses it or when it runs) also counts. When the chain reaches none, or only tests, the code is not optimized, since speeding it up saves nothing: it is listed in the report under "No entry point found" as likely unused, never deleted, bugs noticed in it are still logged, and the developer is asked where it is used. Before, it stayed a ranked item with unknown reachability.
- **Every file loads less.** The source lists at the end of each file moved to `references/`, which the agent reads only to verify a claim. The machine-learning, image, geometry, and simulation traps moved from `BEHAVIOR-TRAPS.md` to a "Behavior traps" section in the matching `techniques/` file, which `BEHAVIOR-TRAPS.md` names for code in those domains. All files were reworded to be shorter, with no rule, step, fact, or example removed.
- **Caches see writes from other processes.** A new trap, "Writers outside this process": when other processes, machines, or jobs share the data, a cache inside one process must detect their writes on every read (a version number or change counter the data source keeps) or cache only data they never change. In write mode the agent decides this before writing: it writes the version that keeps exact results and offers the faster, possibly stale version as an option, instead of shipping it and asking afterwards.
- **Fewer wasted steps.** The agent runs tests the way the project documents them instead of guessing a runner, and gives commands that can hang a time limit.
- **Conflicting size sources are reported.** When the README, configuration, code, or tests give different input sizes, the agent lists each source and number, says which one it used and why, and asks the developer to confirm when the choice changes a ranking or a design. The report header has a required "Input sizes" section that lists each size, its source, and every disagreement between sources.
- **Complexity is reported in every size variable, with the lower bound.** Apply results, the final summary, and write mode's performance decisions give each item's complexity before and after in every size variable (O(n·k) → O(n), not only O(n²) → O(n)) and the lower bound with its reason, or "unknown" with why.
- **Sizes come from the project's configuration first.** Before estimating sizes, in every mode and even for one named function, the agent reads the configuration and deployment files and the README for production sizes. Apply results open with the sizes used and their sources.
- **Callers' use of a result is part of the contract.** For each caller, the agent reads what it does after the call (changes, appends to, keeps, or encodes the result, or changes the arguments it passed) and names those callers, so a rewrite that returns shared memory or a different empty value is caught.
- **Measured numbers are checked against the output.** A number labeled measured must appear in a command's output from the session, or be computed from it with the arithmetic shown; projections are estimated even next to measured numbers. The agent checks every measured number before finishing.
- **Every cache or index gets a memory estimate:** its bound, its size in bytes across every copy that can exist at once, and the memory limit from the project's configuration it was compared with.
- **Shared state is tested under concurrent callers.** When new code adds a cache, memo table, index, or counter that several threads, goroutines, or workers can reach, the agent tests it concurrently, with the race detector or thread sanitizer where one exists.
- **Caching checks what callers do with the result.** Before caching, write mode reads each caller after the call; if any changes or keeps the returned value, the cache hands out copies or caches only the inputs.
- **Bugs are recorded in any code the agent reads,** not only in the function it optimizes: other functions in the same file, callers, and helpers.
- **The skill loads for more new-code requests:** code that walks trees, graphs, or parent/child links, or that handles input from users or public APIs, even when the request does not mention speed.
- **New traps and tests:** cyclic structures (an iterative rewrite without a visited set loops forever where recursion failed fast), and round-trip tests when new code reads what existing code writes.

### Fixed

- **Complexity and behavior claims checked across every skill file, and about 60 corrected.** The ones that could lead an agent to a slower or wrong choice:
  - Dijkstra with a heap is slower than the array version on dense graphs.
  - A deque does not make inserting in the middle O(1).
  - One multi-source BFS gives only the distance to the nearest source.
  - Components answer reachability only in undirected graphs.
  - A rolling hash returns to O(n·m) when there are many matches.
  - De Casteljau evaluation is O(d²), not O(d).
  - A Fenwick tree cannot answer subtree minimum or maximum.
  - Total unimodularity gives integer solutions only with integer data.
  - Welford's method is no more accurate than the two-pass variance.
  - Standard cardinality sketches fail after about k adaptive queries, not k².
  - Rust's `HashMap` order varies per map, not only per process.
  - glibc's `qsort` is stable in practice.
  - Python's `median` does no exact arithmetic.
  - Java's single-character `split` compiles no regex.
  - C build files alone no longer select the C companion file for C++ projects.
- **Citations corrected:** the LCS hardness result (Abboud, Backurs, and Vassilevska Williams), the differential-privacy method for robust streaming (Hassidim et al.), and the author list of the SODA 2026 cardinality-sketch paper.

### Added

- **For contributors:** `docs/ARCHITECTURE.md` (what loads when, where each idea lives), `CONTRIBUTING.md`, issue and pull-request templates, `CODEOWNERS`, and a dev container with the JDK, Ruby, Node, Rust, Python, and Swift toolchains.
- **Installing a specific release** is documented in the README (the tag's `skills/` folder URL).
- `docs/EVAL-PLAN.md`: the plan for the next evaluations (hostile inputs, security side effects of optimizations, unusual problems, and write mode, on Sonnet and Opus).

### Removed

- **The evaluation harness (`evals/`), the examples (`examples/`), and all their results,** including the results quoted in the README and in the 0.1.0 notes below (the published v0.1.0 release page keeps its original notes). The skill will be benchmarked from scratch under `docs/EVAL-PLAN.md`, and only those results will be published.
- **The CI checks that depended on the harness** (token budgets, cross-references, rule evidence), `docs/RULE-EVIDENCE.md`, and the harness's `.gitignore`.

## [0.1.0] - 2026-11-01

The first release. Install it with `npx skills add https://github.com/protechnocrats/algorithmic-intelligence --skill algorithmic-intelligence`.

### What the skill does

- **Three modes.** Report mode analyzes existing code and changes nothing; apply mode optimizes the code the developer names, one item at a time; write mode builds new code with efficient algorithms and data structures from the first version. The agent states the mode it picked.
- **Fourteen mandatory rules,** among them: behavior is never changed without the developer's approval of that specific item; every change is verified with differential tests that compare the original and the optimized code; memory stays bounded across every copy that can exist at once; every call counts at its real cost, built-in and library calls included; lower bounds are stated with their basis and never invented; commits happen only when the developer authorizes them.
- **Analysis:** contracts, reachability from real entry points, cost along the call chain, the limiting resource (CPU, memory, I/O, network, lock, queue), and exposure (untrusted input, secrets, hard deadlines), with worst-case reasoning where attackers control the input, including adaptive adversaries that can observe outputs.
- **A discovery method** (`DISCOVERY.md`) for problems no known technique fits: 19 moves drawn from Knuth, Bentley, Dijkstra and Gries, Pólya, Karp, Tarjan, Mitzenmacher, Leiserson, Sedgewick, exchange arguments, parameterized algorithms, relaxations and duality, conditional lower bounds from fine-grained complexity, derivation by program transformation, and algorithms with predictions; a research log; and a table of which move to try when one stalls.
- **Verification:** four levels (tested, property-checked, exhaustively checked to a stated bound, proven), with "check the check": differential tests must catch a planted difference and pass with the original on both sides before they count.
- **Measurement:** predictions written before benchmarking, doubling experiments, an A/A run for the noise floor, sound statistics, memory measurement, the changed code's share of the whole operation, and a check that a proxy metric implies the real goal.
- **Languages:** companion files for Kotlin, Java, Python, Swift, JavaScript and TypeScript, C#, C, and Rust. For any other language the agent builds a profile and, with permission, saves it in the project (`.algorithmic-intelligence/languages/<LANGUAGE>.md`) for later sessions to reuse.
- **Techniques:** core tables plus 16 domain files (graphs and trees; sequences, DP, search, and NP-hard problems; strings and text; math and numerics; machine learning; images and signals; geometry and CAD; games and simulation; spatial data; hardware and concurrency; data at scale; optimization and scheduling; hostile inputs; distributed systems; queues and latency; specialized data structures).
- **Reports:** `OPTIMIZATION-REPORT.md` written once in report mode and never rewritten, `APPLY-RESULTS.md` written once in apply mode, and `BUGS-FOUND.md`. Bugs are documented, never fixed on purpose. Behavior changes are listed for review and marked in the code once approved.

### Known limitations

- The skill is written to be agent-neutral, but has only been used with Claude Code.
- Smaller models do not always load the skill for new-code requests from its description alone; the README gives a one-line project instruction for this.
- Formal verification (proofs, model checking) is the least developed of the skill's roles.
