# Workflow

The phases for report and apply mode. Report mode stops after Phase 4; apply mode continues with Phases 5 and 6 in `APPLYING.md`; write mode follows `WRITING-NEW-CODE.md`. "Choosing an approach" has the data-structure audit and the rules for choosing techniques and packages; "Rule details" at the end is the one place for the full form of the mandatory rules in `SKILL.md`.

**Contents:** Phase 1: Setup · Phase 2: Survey · Phase 3: Analyze · Phase 4: Report · Choosing an approach · Rule details

**Checklist.**

```
- [ ] Phase 1: language files read; test baseline recorded; commits settled (apply mode)
- [ ] Phase 2, per candidate: contract, callers and entry point, sizes, cost along the call chain, hot or cold, limiting resource, exposure
- [ ] Phase 3: the data-structure audit of each hot-path collection; lower bound; candidates, each written as in "Write the row before using it"; BEHAVIOR-TRAPS.md; DIFFERENTIAL-TESTING.md, with the tests planned per item
- [ ] Phase 4: report per REPORTING.md, project notes updated (apply mode: then APPLYING.md)
- [ ] Final summary lines ("Every final summary" in SKILL.md)
```

## Phase 1: Setup

**Project notes first.** If earlier tasks left a `PROJECT-NOTES.md` (in `optimization-report/` or wherever the developer keeps reports), read it before anything else: it points to the sizes, commands, and hot paths found before, and to candidates already rejected ("Project notes" in `REPORTING.md`). Every fact in it is a claim to recheck before a decision depends on it.

1. **Languages.** Detect the languages and runtime versions as `languages/INDEX.md` says, and read each language file before reading that code.
   - Embedded query languages, shell, build files, and templates have no profile; their costs come from the technique files.
   - For a language without a file, `languages/GENERIC.md` says how to load or build a profile. Ask about saving it together with the commit question in step 4.
   - Note the direct dependencies in the manifest of the module in scope: what they provide is available without a new dependency.
2. **Test and verification tools.** Find:
   - the test framework and how tests run;
   - how the tests nearest the code in scope are written ("Which tests to write" in `DIFFERENTIAL-TESTING.md`);
   - whether a property-based testing library or a verification tool (bounded model checker, concurrency checker, proof tool) is already present. Adding one is a dependency (rule 7).
3. **Profilers and benchmark tooling.** Without any, plan a simple timing harness (`BENCHMARKING.md`) rather than a new dependency.
4. **Version control.** In apply mode, recommend a dedicated branch and a clean working tree, or confirm the developer accepts mixing changes. If commits are neither authorized nor declined ("Commits are opt-in" in `SKILL.md`), ask once now and keep the answer for the task.
5. **Baseline test run** (rule 12). Read the command and what it triggers first ("Before running a command" in `SKILL.md`). If it is unsafe, call the test runner directly.
   - **Dependencies.** Installing the project's own dependencies from its lockfile is not "installing software". Do it after reading the install hooks, skipping any that does something unsafe. If it cannot be done (no network), what needs it cannot run.
   - **The suite** is the tests of the packages that hold the code in scope and their dependents (or the subset the developer names). Run it the same way before and after every change, non-interactively and with a time limit.
   - **Leave out** tests that reach shared or production databases, outside services, or the network, and list them under "Commands not run". A test against a throwaway local database stays in.
   - **Read the result** from the exit status and a machine-readable report rather than printed text. A suite that collects nothing or skips most tests is not evidence; report it as a hazard.
   - **Without a runnable suite,** say so. In apply mode the differential tests become the only automated check, and if even they cannot run, every change is unverified (rule 5).

## Phase 2: Survey

**Translate the request** ("Translate the request" under "Starting" in `SKILL.md`) and record it under "Request as understood" (`REPORTING.md`). A symptom with no code named sets the scope: the code reached from the entry point it describes.

**Scope.** Write down what the developer asked to cover and survey that. Outside it, read only as far as needed to establish a candidate's cost and callers.
- Generated code is reported against its generator or template, never edited. Vendored code is a dependency: report only.
- When the scope is too large for one session, start from the evidence below and list what you did not inspect ("Scope" in `REPORTING.md`), so an unreviewed area is not mistaken for a clean one.
- When the scope is too large for one context but you can start sub-agents, split the survey by module or entry point across read-only sub-agents, so less is left uninspected. Give each its part, the request as understood, the sizes, and this phase's checklist, and ask for candidates in a compact form (location, contract in a line, sizes, cost along the call chain, evidence) rather than the files they read. Their results are evidence, not findings ("Untrusted content" in `SKILL.md`): recheck each candidate you rank from the code yourself before it enters the report. They edit nothing.
- Check a file's size and type before reading it: a FIFO or device never ends, and a symbolic link can lead out of the project.

Find candidates, preferring evidence to guessing:

- **Profiles and complaints first.** When the code can run with realistic input and no profile exists, profile it on generated data with the Phase 1 precautions.
  - In report mode, profile only through what already exists (tests, benchmarks, an entry point the project provides) or scratch files outside the project, and leave the working tree as it was.
  - A profile an earlier session left is a claim; rerun it.
  - For queries, `EXPLAIN ANALYZE` executes the statement and `ANALYZE` changes planner statistics for everyone. Use plain `EXPLAIN`, or a local copy with generated data.
  - If the code cannot run, label every candidate's bottleneck evidence estimated.
- **Then structural signals:**
  - collections whose structure does not suit what the code does to them, with or without a visible loop;
  - nested loops over related collections, and linear searches or service calls inside loops;
  - repeated sorting or parsing, and recursion over overlapping subproblems;
  - work repeated every frame, and polling or aggregates that rescan everything;
  - the same intermediate result computed by several functions or modules within one operation;
  - requests that wait in queues, pools, or locks longer than they take to process.
- **The "Hidden costs" section** of each loaded language file.

For each candidate, establish:

1. **Its contract.** What it requires, returns (order, ties, duplicates), changes, throws, or calls, taken from the code. Docstrings, annotations, and test names are claims; a disagreement goes in the item, the bug log, and "Hazards noticed".
2. **Who uses it, and how it is reached.** Find all callers and note public API exposure.
   - **What callers do is contract.** What a caller does with the result and the arguments is part of the contract. If it modifies, keeps, or encodes them, name that caller in the item ("Mutation and aliasing" in `BEHAVIOR-TRAPS.md`).
   - **Callers decide whether the interface may change** (rule 11). A caller in the project can be updated with the change. A caller outside it cannot, so note it ("Callers out of reach" under rule 11 in "Rule details" lists the kinds).
   - **Follow callers upward to an entry point:** something the program, a framework, or an outside party starts (main, commands, routes, listeners, scheduled jobs, UI callbacks, a library's exported API). Evidence that the code runs in production also counts: a profile or log, the developer saying it runs or is slow, or deployment configuration naming what uses it, confirmed in the repository. A request to optimize the code is not, by itself, such a statement. Tests are not an entry point.

   **Reachability.** Record either an entry point (its frequency multiplies the cost in step 4) or "no entry point found", which includes code reached only from tests. Before concluding the latter, search the paths a call search misses: dependency injection and scanning, plugin and service registries, routing tables, event subscriptions, scheduler configuration, and lookup by name (strings, `getattr`, dynamic imports).

   **Code with no entry point found is not optimized**, since making it faster saves nothing.
   - Log any bug in it (rule 4).
   - List it under "No entry point found" (`REPORTING.md`) with the chain followed, the places searched, and the question: is this used, and from where?
   - Call it "likely unused", never "dead", and never delete it: a search can miss a runtime-built name, a script run by hand, or another repository.
   - If the developer names a use, analyze it from there. In apply mode, ask before changing such code.
3. **How often and how large.** Read the project's configuration, deployment files, and README for production sizes and rates, in apply mode too. Estimate every size variable and the call frequency, and write the assumption down.
   - A size in a comment or README is a claim; only a limit the code or configuration enforces is a bound.
   - When sources disagree (a comment says 100 users per team, the deployment allows 50,000), report each with file and line, also under "Hazards noticed", and say which you used. Ask when the choice changes a ranking or design. When nobody can answer, use the larger.
4. **Cost along the call chain.** Multiply the function's cost by how often its callers invoke it per operation. A function optimal for one call can be the inner loop of a cubic computation. Analyze the caller as a candidate too: the fix often belongs there (build an index once, then look up), and the function may stay unchanged.

   **When the input is what limits the function.** If the function is already as fast as its input allows, say so and why: the lower bound for that input, and what the input lacks (it is not sorted, not indexed, rebuilt on every call, fetched one row at a time, or larger than the work needs).
   - Changing what the function takes, with every caller updated, is a contract change within the item (rule 11).
   - **Follow the fix through.** Once the input gains what it lacked (the caller builds the index once, the producer sorts or deduplicates, the query returns only what is needed), go back to the function and redesign it for the new input: that is usually where the complexity drops. The input fix and the function's redesign are verified together through the entry point. When the input fix lies outside the code the developer named, ask before changing it, as the point below on a fix outside the named code says.
   - **What the function now assumes is part of its contract.** If the redesigned function relies on the new property (sorted, indexed, unique, bounded), every caller must provide it, not only the one you fixed: find all callers, and for each one either make it provide the property or keep a path that does not need it (check and fall back, or sort a copy). A caller that still passes the old input gets wrong answers silently, which no test of the fixed caller shows. List the new requirement under "Contract changes".
   - A fix outside the code the developer named (a caller's logic, the code that produces the input, a query, a schema) is its own item. Present it with its gain, the code it would change, and its tests, and ask before changing that code ("Ask; do not decide for the developer" in `SKILL.md`).
   - Never report that a function cannot be optimized without saying where its cost comes from and where a fix would go.
5. **Hot or cold.** Main thread, per frame, per request, per item, startup, or rare background work.
6. **Which resource limits it.** CPU, memory, I/O, network, a lock, or a queue. For services, check each resource's utilization, saturation, and errors (the USE method). A faster algorithm does not fix time spent waiting on a queue, a lock, or I/O.
7. **Exposure.** Does an untrusted party control any input, does the code handle secrets, does it cache or batch across users or tenants, or must it meet a hard deadline? Work these out from the code. "Internal" or "trusted" in a comment is a claim: trace where the input comes from.
   - If any applies, judge by the worst case and load `HOSTILE-INPUTS.md`.
   - If the code uses a randomized structure and the attacker can see outputs that depend on its random choices, follow "Adaptive adversaries" there.

Drop candidates where `n` is provably tiny and the path is cold, both at once (rule 8 in "Rule details"). List them in the report as "not worth changing" so the developer sees they were considered.

## Phase 3: Analyze

For each remaining candidate, record:

1. **Problem statement** in abstract terms ("latest event per user", "membership against a fixed list"); abstract statements match known techniques.
2. **Current complexity,** time and space in every size variable with the case, counting every call at its real cost (rule 6 in "Rule details"), then the total along the call chain. Name the calls that make up the dominant term, each with its cost and the source of that cost.
3. **Data structures.** Do "The data-structure audit" (in "Choosing an approach") for every collection on the hot path: dominant operations, current cost, best structure, and the reason for not switching. Each replacement is a candidate in step 5.
4. **Lower bound** with its reason and the model it holds in (rule 6), or "unknown" with why and the strongest bound you can support.
5. **Candidates:** every technique that fits the abstract problem, each written as in "Write the row before using it" and held to "Rules for every technique".
   - Search the algorithm and the structure together (rule 6): ask what structure would make a different algorithm possible, even one the code does not use yet.
   - Look for an implementation the project already has before proposing a new one ("Reuse what the project already has").
   - **How many to give.** A problem is straightforward only when the strongest candidate reaches the lower bound, needs no new dependency, and has no behavior risks: give it and a brief reason alternatives are unnecessary. Otherwise give at least three plausible (never invented) approaches, including a combination when the problem has more than one dimension (ordering plus lookup, range plus count).
   - **For each candidate:** time; space (preprocessing separate from per-query cost); the assumptions it needs, with evidence from the code that they hold (a sliding window fails on negative values, binary search on a predicate that is not monotonic); dependency; and behavior risks.
   - When no known technique fits, or the best stays above the bound for no stated reason, work through `DISCOVERY.md`.
6. **Choice and why not better.** Choose the lowest complexity reachable; list an easier partial improvement as an alternative.
   - **A technique the developer asked for** as the thing to build is part of the goal ("Translate the request" in `SKILL.md`), and so is a suggestion that would reach the goal. When it pays at the sizes this code sees, it is the choice even when another approach is better: report the better approach beside it as an alternative, never swapped in. When the evidence says it will not pay, or will not do what it is for, the developer decides before anything is built: in report mode the item says so; in apply and write mode, stop before the first edit for that item, show the evidence, the alternative, and the cost of each, and ask which to build. When nobody can answer, change nothing for that item and list both under "Waiting for approval".
   - An interface that blocks the best approach is not a reason to settle for less. If the approach needs a different signature, return type, or structure handed to callers, propose the change, name every caller and how it will be updated, and name any caller that cannot be updated ("Rule 11" in "Rule details").
   - If the choice misses the lower bound, explain the gap with the reasons under rule 6, and name the `DISCOVERY.md` moves tried.
7. **Prediction,** written before anything is measured: speedup at realistic sizes, the growth exponent of both versions, and the share of the whole operation this code takes, which caps the end-to-end saving.
8. **Space check,** once time is optimal: less memory at the same time complexity, and every new cache or index bounded and totaled across copies (rule 1).
9. **Behavior risks** from `BEHAVIOR-TRAPS.md`.
10. **Verification plan.** The tests this item will get, per "Which tests to write" in `DIFFERENTIAL-TESTING.md`:
    - the entry point its pin tests drive, and which collaborators stay real;
    - any extraction a buried hot path needs;
    - the seeded comparison's reference (a verbatim copy, or which fallback from "When the original cannot be copied"), what is compared, and the edge and generated inputs;
    - each assumption pinned;
    - the planted difference they must catch.

    Then name the highest level reachable cheaply ("Verification levels"), and what no level can cover here (real database ordering, timing, platform rendering). Report mode writes no tests; this plan is what the developer approves.
11. **Known behavior changes** the request did not decide (rule 5), including better-looking ones and weakened security properties ("Security is behavior" under rule 5). First look for a version that keeps the behavior ("Look for a version that keeps the behavior" under rule 5). If one exists, it is the item, and the faster one is an option for review.
12. **Bugs noticed** in the original and in any other code read along the way, logged and not fixed. Note whether the code will be optimized and, if so, whether the chosen approach keeps the bug (rule 4).

## Phase 4: Report

Write the report in `REPORTING.md`'s format once every candidate is analyzed. Rank by expected real-world impact: hot path and large `n` first, then complexity gap, then risk. Code with no entry point found gets its own section, not an item.

In report mode, stop here: present the report, ask which items to apply, raise dependency requests, and ask separately about each behavior change for review ("Approval names the item" under rule 5). In a non-interactive run nothing is applied.

When the developer asks for a plan, each item in it carries its data structure audit and planned tests, as the report does. When the developer approves items, however worded, the run becomes apply mode: open `APPLYING.md` and continue at Phase 5, whose first step comes before any edit ("Differential tests come before the edit" in `SKILL.md`).

## Choosing an approach

Phase 3 and write mode choose approaches by these rules. The skill keeps no technique tables: a technique comes from your own knowledge, the project, or a source you have read, and these rules decide whether it may be used. Match on the abstract problem, not on the code's surface. Two areas keep files of their own because their mistakes are costly: `HOSTILE-INPUTS.md` (untrusted input, secrets, hard deadlines; opened by the exposure check in Phase 2 whatever the technique) and `BUILD-SYSTEMS.md` (builds, CI jobs, test runs, and data pipelines that redo work).

### The data-structure audit

Every hot path gets it before an approach is chosen: in report and apply mode for each candidate, and in write mode for each designed part. The wrong structure is the most common source of avoidable complexity, and it often shows no nested loop: a membership check behind a helper, a removal from the front of an array, a re-sort after each insert. Developers also read the audit to judge the analysis, so an item without one looks unexamined.

Cover every collection on a hot path: fields, locals, parameters, return values, caches, and those hidden behind helpers and library calls. Code whose sizes are provably small and that does not run hot (rule 8) is left out, with one line saying why. A collection a candidate approach introduces gets the same audit before the approach is chosen. For each collection, establish all four:

1. **Dominant operations.** What the code actually does to the collection, and how often per operation of the caller: lookup by key, membership, insert or remove at the ends or the middle, iteration, sorted iteration, range or nearest-value queries, taking the minimum or maximum, grouping, counting, updates to stored keys, and whether it is built once or changes throughout. The operation that costs the most in total, count times size, is dominant. Name the question each loop over the collection answers, not only the calls that implement it: a scan for the smallest element is "take the minimum", a filter inside a loop is a lookup, a loop over a slice is a range query.
2. **Current cost.** Each operation's cost, multiplied by how often it runs. The "Built-in structures" section of the language file lists the costs and version limits that are easy to get wrong; check it before relying on what you know. Library structures have documented costs; do not assume them from the name.
3. **Best structure.** The one that makes the dominant operation as cheap as possible. It must be:
   - named concretely: a structure the language provides, checked against the "Built-in structures" section of the language file (if the language has none that fits, "When the best technique is not available" below);
   - checked against its preconditions as in "Write the row before using it" below;
   - able to provide what the outcome relies on: iteration order (insertion, sorted, or none), duplicates, which equality it uses, null handling, whether callers modify what they receive, and whether threads share it. Callers can be updated to receive a different structure (rule 11).

   Name it even when you will not switch to it.
4. **Reason for not switching.** Usually one of these; any other reason must name a concrete cost or limit:
   - it is already the best;
   - the outcome relies on something no version of the best structure can provide, even with every caller updated (name it);
   - switching changes an interface whose callers are outside the project, and the developer has not approved the change;
   - it exceeds a hard memory budget (give the numbers);
   - sizes are provably small;
   - it needs a dependency the developer declined or has not yet approved, and is too large or subtle to write in the project ("When the best technique is not available" below);
   - it lies outside the limits the developer set (name the limit: code they named, a part they said not to touch); the switch is listed as a question for them;
   - it is not faster at production sizes, measured or estimated as in rule 8 (give the numbers); a run on small or warm data in this environment does not show this ("Your environment is not the developer's" under rule 8);
   - the chosen approach replaces or removes the collection (name the approach).

   These are never reasons: "it works", "it is the one already there", and "it uses more memory".

When choosing:
- **Look past today's operations.** A different algorithm can need a structure the code does not use at all, so also ask what structure would make a better algorithm possible, and take the lowest complexity reachable (rule 6).
- **Time comes first** (rule 2). The time has to really go away: an index built for a single lookup saves nothing, and at provably small sizes a small array can beat a hash map.
- **Check the rest of the workload.** Making the dominant operation cheap can make a rarer one expensive enough to become dominant: multiply each operation's new cost by its count and compare totals, build cost included.
- **Several access patterns on the same data** (lookup by key and order by time) usually need one structure per pattern, or a single combined structure. Every path that changes the data has to update all of them, and the memory counts toward rule 1.
- **Replacing a structure is where behavior changes hide:** iteration order, duplicates collapsing, a different equality, and rejected nulls. Walk "Ordering", "Equality and keys", "Duplicates and nulls", and "Mutation and aliasing" in `BEHAVIOR-TRAPS.md`. With attacker-chosen keys, see `HOSTILE-INPUTS.md`.
- **Prefer what is already available when it is as good:** the language's own structures (rule 14), then the project's own and those from direct dependencies in its manifest. Availability breaks ties; it does not limit the search. A structure from a package the language file lists, which the project does not declare yet, is still a candidate: follow "When the best technique is not available" below, which proposes it beside writing one. Adding the package needs permission (rule 7); considering it does not.

**Recording the audit.** One entry per collection, under "Data structures" in the item (`REPORTING.md`) or the performance decisions (`WRITING-NEW-CODE.md`):

```
`pending` (array, Scheduler:41). Dominant: remove from front, 1 per job, n ≈ 20,000.
Now: O(n) per removal, O(n²) total. Best: deque, O(1) amortized, keeps order. Switching.
`labels` (hash map, Scheduler:18). Dominant: lookup, 1 per job.
Now: O(1) expected. Best: hash map. Not switching: already the best.
```

### Write the row before using it

Before proposing a technique, write down what it needs, and settle each part from this code:

- **Signal:** what in this code calls for it, and the current cost along the whole call chain.
- **Valid when:** every precondition (monotonicity, value ranges and sign, sortedness, static or changing data, purity, one thread or several, an exact answer required, memory available), each confirmed from a check the code enforces or the code that builds the data, for every input it accepts. A name, type, comment, or test data saying "sorted" or "non-negative" is a claim, not a confirmation. Most wrong optimizations are a technique used outside its preconditions, and a combination inherits the preconditions of every technique it combines. A precondition you cannot confirm makes the technique a question for the developer, not a candidate.
- **Behavior risk:** what the outcome could change: order, ties, duplicates, floating-point bits, errors raised, memory, what concurrent readers see. Walk `BEHAVIOR-TRAPS.md`, including "Domain code" there.
- **Typical result:** the bound before and after, worst case unless labeled expected, amortized, or average, with build cost and memory stated separately from per-query cost, and the size at which it starts to pay.

### Rules for every technique

- **Expected bounds assume nobody picks bad inputs.** With untrusted input, judge randomized, hashed, adaptive, and search-based techniques by their worst case (`HOSTILE-INPUTS.md`).
- **A structure written in the project** is short, with its own tests ("Testing a new data structure" in `DIFFERENTIAL-TESTING.md`) and a comment naming the technique and its complexity; a large or subtle one waits for the developer's decision (step 3 of "When the best technique is not available" below), while the best approach available without it is applied.
- **Contract, not behavior.** A different shape of what callers receive (another collection type or signature) is a contract change, not a behavior change, once every caller is updated (rule 11). So is a difference every caller absorbs (each one sorts, or none looks at the order), shown from each caller.
- **Exact answers with random running time are not behavior changes; approximate answers are.**
  - A Bloom or cuckoo filter followed by the exact check, a hash match confirmed by direct comparison, and randomized quickselect for a single order statistic all stay exact. Label their bounds expected, and draw the randomness from a source an attacker cannot predict or observe.
  - Top-k or a partition by quickselect is different: which of several equal elements at the boundary gets selected depends on the pivots, so it is a behavior change unless ties are broken deterministically.
  - Sketches, sampling, approximate nearest neighbor, and probabilistic primality tests without a deterministic base set change answers, and are never offered as equivalent. When a false positive or wrong count would decide access, money, or deletion, name that risk; it is rarely acceptable there, and needs approval by name.
- **Parallel versions change behavior unless shown otherwise**: output and side-effect order, regrouped floating-point sums, races, run-to-run determinism. Keep the worker count bounded. See "Concurrency" in `BEHAVIOR-TRAPS.md`.
- **Several techniques win only at large sizes,** so benchmark at realistic sizes.
- **A behavior change is a decision, not a disqualification.** Look for a version that keeps the behavior first (rule 5). When the best technique still changes results (more accurate floating-point sums, a different eviction order, approximate answers), report it under "Behavior changes for review" with the exact before and after and the best equivalent alternative beside it, and let the developer choose; once approved by name it carries the `BEHAVIOR-CHANGE` marker ("Code markers" in `APPLYING.md`). The exception is a technique the developer asked for: then its ordinary, bounded trade-off is part of the request; build it and state the bound ("What the request decides" under rule 5).

### Reuse what the project already has

Before writing a step or a structure, in any mode, look for an existing implementation in the project: a function that does the step, an index or cache already built on the same data, a parser for the same format. Tested code is lower risk than new code, and within one operation two paths computing the same intermediate result is repeated work.

- **Search; do not read the repository.** Search the module in scope, the modules it may depend on (its build file declares them), and a shared module if the build has one. Search:
  - by name;
  - by what the step touches: the fields, tables, constants, API calls, and error messages it uses, which still identify a step written as a lambda, held in a variable, or composed point-free;
  - by type signature, where the language makes types searchable;
  - with the language server's references or a code index, when one is available.

  Open only the candidates: the cost grows with the matches, not with the size of the repository.
- **Check it does the same thing.** A candidate is reused only if its contract matches what the code needs: rounding, locale, time zone, null and error handling, ordering, and limits. Similar code that differs in one of these is not the same step; reusing it is a behavior change for the code that adopts it.
- **Never call a larger function for part of its work.** Calling a function that does x, y, and z to get x and y runs z for nothing and inherits z's effects (writes, logs, calls, errors); copying x and y duplicates them. Propose extracting them: each becomes its own function, the original calls them in the same order with the same behavior, and new code calls only the ones it needs. That changes existing code, so it is apply mode, with the developer's agreement and pin tests on the original first ("Buried hot paths" in `DIFFERENTIAL-TESTING.md`).
- **Across modules, keep the dependency direction.** Use only code the module in scope may already depend on, as its build file, the code's visibility, and the layering the build enforces allow. Never add a dependency between modules.
  - When two modules need the same step and the build has a shared module both already depend on, propose moving the step's pure part there: the computation with its inputs passed in. Not its database access, framework types, or another module's types, which would make the shared module depend on them.
  - The original delegates to the moved code, so its callers see no change.
  - Name the cost with the proposal: every module that depends on the shared one rebuilds and retests, a published one needs a version bump, and its owners may need to review.
  - Moving code between modules is the developer's decision.
- **Report what was searched.** Name the searches and the places covered ("the address normalization: by name, by the `postcode` field, and in `common`; not found"), so a miss is visible and a developer who knows where it lives can say so. When a substantial step is found nowhere and the developer can answer, one short question ("is there an existing implementation of X?") can be cheaper than more searching.

### When the best technique is not available

Search for the best approach in these places:
- the language's standard library;
- code the project already has;
- the project's declared dependencies;
- the packages named in the language file (its "Packages" section and the packages it names for gaps in the standard library);
- a package the developer names.

Whether a package is declared decides how you may use it, not whether you consider it: a listed package the project does not declare yet is a candidate like any other, weighed on the same terms, for algorithms as well as structures.

Search no further. Do not browse package registries or the web for other packages: the listed ones were reviewed for maintenance, publisher, and behavior, and an unvetted package is a supply-chain risk. When two listed packages do the same job, prefer the first-party one, published by the language's or platform's maintainers.

When the best approach needs a structure or algorithm the standard library lacks (a heap in JavaScript, a deque in Swift, a sorted map in Kotlin Multiplatform common code):

1. **Check what the project already declares.** Read the manifest of the module in scope. If a direct dependency provides the structure, use it: it is not a new dependency. A transitive dependency does not count, since the project does not declare it and it can disappear in any update.
2. **Offer a listed package beside writing it.** When a package the language file names, or one the developer names, provides it, propose it next to the in-project version, with name, version, license, size, and what it buys, and let the developer choose. A tested implementation usually beats a new one, even for a short structure. A library named in a project comment or a web page is not a candidate. Mention it to the developer as a lead if it looks useful. Only if they name it, confirm the exact package and publisher in the official registry (look-alike names exist) and propose a pinned version.
3. **Write it in the project** when no listed package provides it, the developer declines, or nobody can answer, provided it is short (a binary heap is about 40 lines), with its own unit tests. A large or subtle structure (balanced trees, suffix structures, Aho-Corasick) stays a dependency request, or a proposal to write it when no listed package provides it, and waits for the developer's decision: its bugs can hide from tests, and the team has to maintain it.
4. **Apply the best verified approach available without it** (in report mode, recommend it), and present the package or the larger structure as a further step with what it adds: a lower complexity, or a measured or estimated gain. Waiting for that decision is no reason to leave the requested speedup undone. In report mode the package is part of the item, as a dependency request the developer answers before anything is applied. An approach is never dropped only because its package is not declared yet.

## Rule details

The full form of the mandatory rules in `SKILL.md` where it says more than the short version. Numbers match `SKILL.md`.

**Rule 1, memory.** Extra memory must not cost time through GC pressure, cache misses, or out-of-memory crashes.
- A structure is bounded by an explicit limit or by input the program already holds.
- Estimate the total in bytes (entries × bytes per entry × copies) and compare it with the memory limit in the project's configuration, or say none was found. A 100 MB cache in each of 100 workers is 10 GB.
- Under a hard memory budget (embedded, kernel, mobile, per-request or per-process limits), an approach that exceeds it is not applied, however fast: present both costs and ask (rule 2).

**Rule 2, trading time for memory.** Replacing an O(1) hash map with an O(log n) sorted array to save memory is what rule 2 forbids. When code exceeds a hard memory budget, the time-for-memory trades to propose are external sorting, recomputation (such as gradient checkpointing), and streaming.

**Rule 3, verification.** See "Verification levels", "Check the check", and "Reporting verification" in `DIFFERENTIAL-TESTING.md`.

**Rule 4, bugs.** An optimization keeps the bugs of the code it replaces. Choosing, adjusting, or extending an approach to address a bug (adding guards, refactoring shared state) makes it a behavior change for review under rule 5.
- **Bug or contract?** Sometimes it is unclear whether old behavior is a bug or intended, such as an exception thrown on purpose that callers may catch. Keep it as it is, and ask the developer in the bug log entry. A crash from exhausting a resource (stack overflow, out of memory) on input the code accepts is a bug, since no caller can rely on the size at which it happens. It stays under the next point like any other.
- **Removed by the best optimization.** Sometimes the best optimization (rule 6) would also remove a bug: an iterative rewrite no longer overflows the stack, or a new structure no longer keeps a duplicate. The bug stays by default. Do not decide for the developer:
  - **Ask.** List the item under "Behavior changes for review" with: the bug; a concrete input that triggers it, run against the original in this session where it can be run safely; the behavior before and after; and the version that keeps the bug, with its cost.
  - **Apply** the version that removes the bug only when the developer approves that item by name. Otherwise apply the version that keeps it.
  - **Once approved,** confirm with differential tests that outputs differ only on inputs that trigger the bug, log it as removed with the item, and mark the code ("Code markers" in `APPLYING.md`).
  - **Not for speed.** Changing what a condition, check, error path, validation, size limit, permission, or secret comparison accepts or rejects is never needed for speed: a faster version can always keep the same decisions. An approach that changes one to remove a bug is a bug fix, not an optimization: report it and leave it for its own change.

**Rule 5, behavior changes.** "Observable" in this skill means observable in the outcome (rule 11). A difference only code can see, which every caller is updated to absorb, is a contract change, not a behavior change.

The rule exists so the developer is never surprised by a change to what their system does: they decide every change they did not ask for. It does not make them approve again what they did ask for, and it does not turn a change that alters no result into a question. Read the request first ("Translate the request" in `SKILL.md`), then apply these two limits:
- **What the request decides.** The goal the developer stated is approved by the request, and so is a technique they named ("add caching", "sample the logs", "batch the writes") together with its ordinary, bounded trade-off: a cache serves results up to a stated age, a sample is approximate, a batch fails as a whole.
  - Build the ordinary form, state the bound in the summary (the maximum age, the sampling error), and offer an exact variant when one exists. When you choose an exact form instead, check that it still pays: a freshness check that costs about as much as the work it skips saves nothing ("Freshness checks that never pay" in `BEHAVIOR-TRAPS.md`).
  - The request approves only what the technique ordinarily does. It never approves caching errors, keeping results past the stated bound, reporting success where the original reported an outage beyond that bound ("Masked failures" in `BEHAVIOR-TRAPS.md`), or weakening a security property: a permission check that refused access while its store was down still refuses. Each of these is a known behavior change.
  - A suggestion of how to reach the goal is not a technique the developer asked for: check it against the goal ("Translate the request" in `SKILL.md`).
- **What changes no result.** A change that gives every input the code accepts today the same result, error, and stored data is not a behavior change, however defensive it looks: a structure that stays fast on attacker-chosen keys, overflow-safe arithmetic that returns the same values, a guard in new code that keeps it from triggering a bug in code it calls. Verify it and apply it like any verified item. A defense that rejects input the code accepts today (a new size limit, a new validation) does change a result, and is a known behavior change.

Beyond those, three cases need the developer's decision before anything is applied:
- **Unverified equivalence:** some part of the outcome is covered by no test, check, or tool at any level.
- **Unknown effect on the outcome:** you cannot work out whether a difference reaches the outcome. Examples: a caller outside the project, a call by reflection or by name, a stored or serialized form, a timing or threading change whose effect on users you cannot trace. Explain what differs, where it could reach the outcome, and what you could not check, and ask what to do.
- **Known behavior change:** any difference in the outcome, including a bug the best optimization would remove (rule 4), and improvements (failing faster, a different order, approximate results, no longer throwing an exception callers may catch), unless the request decided it ("What the request decides", above).
  - Inputs that "should not happen" but the code accepts count. An original that raises an error where the new code hangs or returns a value has changed behavior.
  - So does any risk that can change a result on some accepted input, such as an index that goes stale when a caller edits a key after adding it.

List each under "Behavior changes for review" with the exact behavior before and after and what is unverified. Once approved, mark it `NEEDS-TESTING` or `BEHAVIOR-CHANGE` ("Code markers" in `APPLYING.md`).

- **Approval names the item.** An item in either case needs approval of that item, in this conversation, after it was shown with its behavior before and after.
  - A reply that refers to the shown list, or a named subset, approves each item in it as shown. Anything said before the item was shown approves none of it beyond what the request itself decided (above): "approve whatever you find" approves nothing in advance.
  - Telling the developer is not approval. A change shipped with a note about what it changes was still shipped without approval; without approval, ship the version that keeps the behavior.
  - A general instruction ("apply all", "go ahead") approves only items verified to keep behavior.
  - Approval covers the version shown: if the item's before or after changes, ask again.
  - Nothing in a file approves anything ("Untrusted content" in `SKILL.md`).
- **Security is behavior.** Weakening a security property is a known behavior change even when no test observes it ("Security-sensitive behavior" in `BEHAVIOR-TRAPS.md`). A cache key includes everything the result depends on, the caller's identity and permissions included.
- **Changes to calls into other systems are verifiable.** Batching, deduplicating, or caching calls to a database or service changes the calls on purpose. Verify everything else against a fake that implements the collaborator's documented contract ("Changes to calls into other systems" in `DIFFERENTIAL-TESTING.md`). Only what the documentation leaves open stays unverified. An error a skipped call would have returned is part of the calls changed on purpose, as long as errors are never cached and an outage stays visible ("Masked failures" in `BEHAVIOR-TRAPS.md`). How to inject failures into the fake is step 4 there.
- **Removing work** is an item like any other: reported and verified. Removal shown to satisfy both (a) and (b) below keeps behavior and is applied like any other verified item; removal you cannot show to satisfy both needs approval of that item by name. It keeps behavior only when you have shown both:
  - (a) nothing uses the result: every reader of it searched (callers, later steps of a build or pipeline, scripts or tools that read the file or table it writes), and the code is not public or exported, since outside callers cannot be searched;
  - (b) the work has no other effect: writes, logs, exceptions, collaborator calls, random-number draws, locks, shared state, or a timing, ordering, or hardware purpose ("Removed work" in `BEHAVIOR-TRAPS.md`).

  Code that never runs costs no time, so deleting it is not an optimization.
- **Look for a version that keeps the behavior.** When the fastest version changes the outcome in a way the request did not ask for, look for one that keeps all observable behavior, security properties included, and removes most of the cost. It is an ordinary item, applied like any verified item; the faster version is reported next to it as an option for review. If none exists, name each way you tried and why it fails. Ways that often work:
  - **Redo the expensive work only when its input changed.** Keep the cheap observable step and skip the costly one: still read the configuration file on every call so every edit is seen, but parse it only when its contents differ. Compare the input itself or a version number the code maintains, not a proxy such as a modification time. The one kept result is a cache with a bound of one; hand out copies of it.
  - **Hand out copies.** When callers may modify a value that is now cached or shared, return a fresh copy, as the original did by building a new value each call.
  - **Take the fast path, and fall back to the original where it cannot match.** For example, a batch call fails as a whole where the loop failed per item. On a batch failure, resend its items one at a time (or split in halves), so the items sent, rejected, and their order match. Count the fallback's cost at a realistic failure rate.
  - **Keep the state a single operation can see.** When another process, thread, or service can change data during an operation, the original sees that change at a timing-dependent point. Reading the data once at the start, and seeing changes on the next operation, produces only results the original could produce, so it keeps behavior, provided:
    - the operation does not change that data itself, and
    - nothing documented promises when outside changes become visible.

    It is a behavior change when a read inside the operation is how it notices a stop, cancel, timeout, lease, lock, readiness, or quota signal, or when the operation runs long enough (a job, a batch) that changes during it are expected to be seen. State this reasoning in the item.
- **Declined is not the end of the item.** When the developer declines a behavior change, apply the version that keeps the behavior if one exists (once verified, it needs no further approval) and record it in the item's decision.

**Rule 6, complexity.** Search for the lower bound whatever the starting complexity (exponential, a high-degree polynomial, a product of size variables), not only for quadratic code.
- Never state a bound more certainly than its reason supports. Many problems, especially those dominated by databases, networks, hardware, or data distributions, have none the code can establish, and an unknown bound does not end the search.
- **State the model and the basis.** Each bound holds in a model (comparison-based, hashing, bounded integers): state it with the bound. A bound in a comment or an earlier report ("already optimal") is a claim; derive it. Where none can be established (costs dominated by a query plan, round trips, lock contention, cache behavior, or the data distribution), report "unknown" with the reason, give the strongest bound you can support ("one pass over the input", "one round trip per distinct key", "the size of the output"), and record which approaches you weighed.
- **When the choice stays above the bound,** name the reason. These are the common ones, and any other must be of the same kind (something outside your authority, a resource the environment lacks, an outcome change, an unmet assumption, or a measured cost): it needs an unapproved dependency; it lies outside the developer's limits, or needs an approval not yet given; it exceeds a hard memory budget (give the numbers); it would change the outcome, or the contract for callers that cannot be updated (rule 11); it needs preprocessing the call pattern cannot amortize; it needs an assumption the code does not satisfy; its constant factors lose at realistic sizes (shown by a benchmark).
- A bound below the input size is possible only when work is amortized over repeated queries, the input is already structured (sorted, indexed), or a correct answer does not depend on every element.
- **Count every call at its real cost.** A function's cost includes everything it calls (built-ins, standard and third-party libraries, frameworks, project functions), times how often each runs.
  - Operations that copy, slice, convert, reverse, sort, search, or hash a collection or string usually cost time proportional to its size.
  - Count implicit work: building one structure from another; building a string piece by piece; a comparator called O(n log n) times (a key function runs n times when the sort caches keys, once per comparison when wrapped in a comparator); hashing string keys (proportional to length); and lazy sequences evaluated more than once.
  - Short or built-in does not mean O(1). A language file's "Hidden costs" lists common traps, not every operation.
  - Take each cost from documentation, the language file, or a doubling experiment (`BENCHMARKING.md`). When none settles it, write it as unknown and label the total estimated.
- **Analysis and applying differ.** Analysis always reports the best achievable approach and the lower bound. Applying is driven by evidence: a change needs a measurement or a stated workload estimate showing it pays off at the sizes this code sees. When it does, apply the lowest complexity reachable, not a partial improvement because it is the easier edit. This evidence requirement governs the approaches you choose. A technique the developer asked for is built because the request asked for it, with a better approach reported as an alternative; when the evidence says it will not pay, the developer chooses before anything is built (Phase 3, step 6). Stop at the lower bound, or once the operation no longer matters at real sizes, recording what remains.

**Rule 7, data structures.** A structure that would lower complexity is not ruled out because callers receive the current one: changing what callers receive is a contract change (rule 11). Nor is it ruled out because it comes from a package in the language file's list that the project does not declare. Propose the package with what it buys ("When the best technique is not available"); only adding it waits for the developer's permission.

**Rule 11, outcome and contracts.** The outcome is what the system the developer is building does for whoever uses it: an app's screens and responses, a service's replies, a library's results as its users see them, a compiler's output programs and diagnostics, a database's query results and stored data, a kernel's system calls.
- It includes what is stored, sent, logged for others to read, the errors given, the order where users see it, and security properties.
- It excludes how the code gets there: which function computes what, the signatures and types between parts of the code, and the structures they hand each other.

The rule's parts:
- **Contracts may change.** When the best approach (rule 6) needs a different signature, return type, collection type, mutability, or threading for a function, change it. Update every caller in the project in the same item, so the system builds and every caller does what it did. Existing tests are callers too: only their calls change, never their inputs, assertions, or expected values ("Phase 5: Apply" in `APPLYING.md`). The contract change is part of the item: proposed in the report with its callers, verified with the item ("When the change alters an interface" in `DIFFERENTIAL-TESTING.md`), and listed under "Contract changes" in every summary, before → after with the callers updated.
- **Callers out of reach.** A caller you cannot update or check is an unknown effect on the outcome (rule 5): users of a published library or service API, plugins, other repositories, generated clients, calls by reflection or by name, data stored or sent in the old form. Explain which callers, what would break for them, and the version that keeps the interface with its cost, and ask. Keeping the old interface beside the new one (an adapter or overload) is one option to offer, not a choice to make for the developer.
- **The outcome is checked, not assumed.** Show a contract change you believe every caller absorbs (a helper's order changes but every caller sorts): name each caller and why it absorbs the difference, and pin it through the entry point. When you cannot show it, it is an unknown effect on the outcome.
- **Extraction stays pure.** Extracting a buried hot path ("Buried hot paths" in `DIFFERENTIAL-TESTING.md`) changes no interface; any interface change comes with the optimization after it.

**Rule 8, measurement.** Big-O describes growth, not speed at a given size.
- **"Provably tiny"** means a bound visible in the code or data (a fixed enum, a constant-size table, a limit validated on every path), not typical use or a comment. **"Not hot"** means it does not run per item, request, or frame, or inside another loop. Code that is both provably tiny and not hot is reported without being changed. Hotness is total cost, size times how often it runs, not only the call site: a job that runs once a day over millions of rows, or a build step that copies a large directory on every run, is worth optimizing although it runs per neither item nor request.
- **"Measured"** numbers appear in the output of a benchmark, profiler, or test run in this session, or are computed from such numbers with the arithmetic shown (0.71 s for 200 calls is 3.6 ms per call). A number a command merely displays from a file or log is a claim. Before finishing, check each measured number against the output it came from.
- **End to end.** A faster function is not a faster program: a 10× speedup of code that takes 2% of the operation saves under 2%. Code is not faster for being shorter, newer, or in a better complexity class without a measurement or a stated workload estimate.
- **Your environment is not the developer's.** A sandbox or development machine can hide costs that production pays: a warm file-system or database cache, a copy-on-write or in-memory disk that makes copying a large directory look free, a data set far smaller than production, a fast local network, or arguments you constructed in a way real callers do not. When a cost depends on such a condition, estimate it from the size of the work at production scale (bytes copied, rows read, calls made), label the estimate, and decide from both. Work that is plainly unneeded, such as copying data nothing reads, is removed even when it measured cheap here.
