# git-scripts
Some useful `git-`scripts.

# git report

```
git report            # cache hit -> print it; miss -> run the gate (pre-commit), cache on success, print
git report --record   # attest only: write the entry for the current key, run nothing --
                      # and only when --capture left a passing run for this commit's tree
git report --capture [--] <cmd> [args...]
                      # run <cmd> transparently, leaving its output for --record to fold in
```

A cached, dependency-aware report of whether a repo's `pre-commit` gate passes. The cache key covers this
repo and any repos it declares as dependencies, not just this repo's `HEAD` -- useful when repos are
installed/linked against each other so that a dependency's commit changes this repo's behaviour without
moving this repo's own `HEAD`.

**A cache hit says it is one**, on its first line, naming when the entry was produced and at which `HEAD`:

```
git-report: btw, this report is cached -- produced at 2026-08-12T16:14:02+09:00 for HEAD c9ce6a68..., and replayed because nothing in the key has changed since. Nothing was re-run.
```

*Above* the content, never below: a note under a wall of output is read after the reader has already
believed the numbers are fresh. It goes to stdout along with the report rather than to stderr, because
its position relative to the content is the whole point of it. Every entry therefore begins with a
`git-report-cache at=... head=...` header line, and the report is everything after that line -- a hit
prints the notice, then that body. Entries are written to a temp file in the cache directory and
renamed, so a reader hitting the same key mid-write sees either no entry or a whole one.

**Retention:** the key is content-addressed, so a busy repo leaves an entry behind for every distinct
state anyone reported on, and nothing used to remove them. Every 30 days a run prints `report cleanup`
on stderr -- stderr, not stdout, because it is housekeeping and not part of the report -- and keeps only
the 10 most recently *written* entries. A hit does not touch its entry, so an entry that is old but still
being replayed can be swept; the cost of that is one gate run to rebuild it. Only names that are 64 hex
characters are eligible, which is exactly the set of entries: the `last-cleanup` stamp, an in-flight
`.new.XXXXXX`, and an older version's leftover `pending` cannot match and are left alone. A cache directory
with no stamp starts the clock rather than sweeping immediately.

**Dependency file:** a file named `.git-report-deps` at a repo's root, one relative repo path per line,
blank lines and lines starting with `#` ignored. No file means no dependencies.

**Worktrees share one cache.** Entries live in the repo's common git dir (`.git/info/git-report` of the
main checkout), found through `git rev-parse --git-path`, so every linked worktree reads and writes the
same directory. That is sound because the key (below) is path-free -- it hashes `HEAD`s and contents,
never a location -- and it is the point: an attestation recorded by a commit in `repo@task` is exactly the
entry `repo` looks up after `git merge --ff-only task`, so the merge does not re-run a gate that already
passed on the same tree. `.git-report-deps` paths are relative to the *worktree's* root, so a sibling
worktree `repo@task` resolves `../dep` to the same `dep` checkout the main one does; a worktree placed
where a dependency path does not exist fails loudly. Needs git 2.31 or newer (`--path-format`).

**The key:** for each repo in `[dependencies..., self]`, hash `git diff HEAD`, `git status --porcelain`, and
the *contents* of its untracked files (`git ls-files --others --exclude-standard`, so an ignored file is
still ignored) alongside its `HEAD`. A dirty repo is therefore keyed by its actual content, not by a boolean
flag: two different uncommitted states never collide, and a clean repo always collapses to the same
canonical hash. All of that, plus a hash of `git-report` itself, is hashed together into the final key. Both
modes compute this identically -- including from inside a hook, where git exports `GIT_DIR` and
`GIT_INDEX_FILE` (absolute, in a linked worktree) and those would override `git -C <dependency>`: the key's
git commands run with the repository variables cleared, so a worktree's `--record` keys each dependency on
the dependency's own `HEAD`, not on the committing repo's.

The untracked contents are load-bearing rather than thorough. `git diff HEAD` covers tracked changes only
and `status --porcelain` prints an untracked file's *name* but never a byte of it, so editing an untracked
module in a dependency used to leave the key unchanged and replay a report from before the edit. It costs
one read per untracked file in a dependency, and nothing for the repo being reported on: a dirty own tree,
untracked files included, is refused before the key is computed.

**`--record`** writes an attestation (`gate passed at <hash>, recorded at commit time`) instead of running
the gate -- meant to be called right after a commit succeeds. A commit succeeding is *not* by itself proof
the gate passed: git runs `post-commit` for every commit a rebase, cherry-pick or `am` writes, and for
`commit --no-verify`, none of which run `pre-commit`. Recording there once replayed a freshly rebased,
never-tested `HEAD` as `gate passed` on its first line. So `--record` writes an entry only when a capture
of a passing run is stamped with this commit's tree (next section); otherwise it records nothing, says so on
stderr, and the next `git report` is a miss that runs the gate. It refuses on a dirty own tree, same as the
default mode: `pre-commit` validates only the
staged state, so unstaged changes surviving the commit mean the tree isn't what was validated. If the entry
cannot be written, it exits 1 naming the path -- an attestation reported as recorded that was never written
would show as `Passed` under `pre-commit`, which hides a passing hook's stderr. A gate run that passed but
could not be cached keeps the gate's exit status and says so on stderr.

## `--capture`: making a recorded entry carry the gate's numbers

A recorded entry is the entry a worker meets most often -- they start on a clean tree at the recorded
`HEAD`, hit the cache, and get whatever is in it. An attestation alone gives them a colour where a number
was needed: a baseline is *"how many tests before I started"*, and its whole point is to catch a test
silently disappearing, which `Passed` cannot show. A worker once re-ran a full suite under `pytest` purely
to recover the `3196 passed` the gate had already computed and thrown away.

`--record` cannot see that number by itself: it runs as a *post-commit* hook, so its sibling hooks' output
is long gone. So the gate's own test hook hands it over. **The per-repo change is one line** -- prefix the
existing entry, and change nothing else about the hook:

```yaml
      - id: pytest-cov-floor
        name: pytest -m "not slow" + coverage floor
        entry: git report --capture -- pytest -m "not slow" --cov=src/terea --cov-fail-under=63
```

`--capture` runs the command, passes its stdout through untouched, exits with the command's own status, and,
if the command passed, leaves a copy at `git-report-pending` in this checkout's own git dir (`.git/git-report-pending` in a main
checkout). That copy is per worktree rather than in the shared cache, so two worktrees committing at once
cannot fold each other's numbers into their attestations. `--record` folds that copy into the entry it
writes, under the attestation line, so every cache hit afterwards carries the suite's numbers. Nothing else
in the hook changes, and the same one line is the whole change in every repo. Also add `verbose: true` to
that hook if it isn't there already, for the *un*cached path: `pre-commit` discards a passing hook's stdout,
so without it a fresh `git report` prints `Passed` and throws the same number away.

**A capture is stamped with the tree it ran against** (`git write-tree` at pre-commit time is exactly the
tree the new commit will carry, since `pre-commit` stashes everything unstaged), and `--record` uses it only
if the stamp matches the commit it is attesting. This is load-bearing rather than belt-and-braces: a hook
with `types_or: [python]` is *skipped* on a docs-only commit, so without the stamp such a commit would
inherit an earlier commit's numbers as if they were its own. The copy is deleted once read, matched or not.
A failed run leaves no copy at all -- otherwise an attempt whose tests failed would leave one stamped with
exactly the tree a following `git commit --no-verify` of the same staged state carries -- and neither does
`git report`'s own gate run, which is not a commit's gate.

**When no capture matches, nothing is recorded**, and `--record` says so on stderr (hidden by `pre-commit`
for a passing hook, visible in a raw git hook):

```
git-report: no passing gate run was captured for the tree of c9ce6a68... (a rebase, cherry-pick, --no-verify commit, or a test hook not wired for capture); nothing recorded, so the next 'git report' runs the gate.
```

`--record` cannot tell a rebase from a repo whose test hook is not wired for capture, or from a commit whose
test hook was skipped (a `types_or` hook on a docs-only commit), and none of them is a pass. **So an unwired
repo gets no post-commit caching**: the first `git report` after each commit runs the gate, and caches its
result as any miss does. Wiring the test hook with `--capture` and `always_run: true` gives every gated
commit an attestation; without `always_run`, a commit that skips the test hook is simply gated again by the
next report.

**`--capture` never refuses and never fails a commit.** Every step of setting the capture up may fail into
a plain `exec "$@"`, which leaves nothing at all between the caller and the command. Two details are
deliberate rather than incidental: only stdout is teed (merging `stderr` would reorder the command's two
streams and drag unrelated noise into the entry), and it is a foreground pipeline rather than a process
substitution around an `exec`, because procsub leaves the copy being written by a process nobody waits for
-- so output can surface *after* the wrapper exits and a caller reading its log the moment the wrapper
returns can read a truncated one. `git mutate` is exactly such a caller. During a sweep `--capture` writes
nothing and `exec`s, since a mutated run's output is not a report of this tree.

**Wiring `--record` into a commit:** add a hook to `.pre-commit-config.yaml` with `stages: [post-commit]`,
`always_run: true`, `pass_filenames: false`, and `entry: git report --record`, then run `pre-commit install
--hook-type post-commit` once per repo. A hook with no explicit `stages:` runs at *every* installed hook
type by default -- so once `post-commit` is installed, every other hook lacking its own `stages:` will also
fire again after each commit unless the config sets `default_stages: [pre-commit]` at the top level. Add
that line before adding a post-commit hook to an existing config, or the whole gate silently re-runs after
every commit.

Run `tests/test-git-report.sh` to exercise the cache/key logic against throwaway repos.

When `git report` refuses on a dirty tree it also says whether a `git mutate` sweep is in flight, since a
sweep dirties the tree on purpose while a mutation is applied.

# git mutate

```
git mutate - [name...]                  # preferred: read one-use TOML from stdin
git mutate --check - [name...]          # stdin, guards only: mutate nothing, run no tests
git mutate <mutations-file> [name...]   # file paths remain supported
git mutate --recover                    # restore from a stale sweep's snapshot; cmp-verify
  --cmd <shell command>   test command, instead of the pytest hook in .pre-commit-config.yaml
  --timeout <seconds>     per-mutation timeout (default 900)
```

`git mutate -h` is self-contained: it carries the mutations-file format with a worked example, what each
guard refuses, and the exit statuses. Nothing below is needed to author a mutations file — this section is
the *why*, and a worker who has to come here for the *what* has already been given the wrong interface. The
example the help prints is extracted and run through the real guards by `tests/test-git-mutate.sh`, so it
cannot document a mutation the tool would refuse.

Git intercepts `git mutate --help` before an external command can see the option. The installer therefore
puts a small `git-mutate(1)` page in the user man path; it points `--help` at the complete `git mutate -h`
output.

**Run it unpiped.** A sweep is slow — one full test run per mutation, plus a baseline — and it prints one
line per mutation as that mutation finishes, so an unpiped run is a live progress report. Filtering it
through `grep`/`head` buys nothing: the sweep is not spammy (three header lines, one line per mutation, then
the report). It costs the progress, because the filter blocks until the sweep ends — a run that is stuck,
timing out, or refusing every anchor then looks exactly like one that is working. `head` is worse: it can
SIGPIPE the sweep mid-mutation, which is the one way to leave a tree needing `--recover`.

Runs a mutation sweep: for each mutation, guard it, snapshot the files it touches, apply it, run the test
suite, restore the tree, and report **which tests reddened and whether they reddened by an assertion or by
an error**. The point of the tool is that last distinction: an assertion kill means a test checks the
behaviour, an error kill means the mutation merely broke the code and proves nothing about the tests.

**Mutations are TOML.** Prefer passing one-use input directly with a heredoc. This leaves no temporary file
to clean up or accidentally preserve as a stale mutation suite:

```bash
git mutate - <<'TOML'
[[mutation]]
name = "anchor-never-sent"
file = "src/autorp/claims.py"
old = '''        "history": _history_anchor(played),'''
new = '''        "history": [],'''
TOML
```

Use the same form with `git mutate --check -` to validate anchors without running tests. A file path remains
supported when another tool already produced the TOML. Note TOML's rule that a newline immediately after the
opening `'''` is dropped, which is what lets a multi-line anchor start on its own line.

**Several edits, one mutation.** A two-part change -- add something here, drain it there -- stays one
mutation, applied and reported as one: list `[[mutation.edit]]` tables instead of the three keys, each table
carrying its own `file`, `old` and `new`. Internally a mutation is always a *list* of edits, so a two-part
change stays declarative instead of needing special-casing in the tool; the flat spelling is that list with
one element, which is why the two produce byte-identical output. One `[[mutation]]` may not use both
spellings -- carrying `[[mutation.edit]]` *and* a top-level `file` is refused rather than guessed at, since
either reading silently drops an edit.

## Nothing persistent -- and why a committed mutations file is not offered

**The tool is stateless.** Mutations are passed on stdin for one invocation and forgotten. A file path is
supported, but there is normally no mutation file to create, ignore, clean up, or commit.

The tempting design is a `mutations.toml` checked into each repo and re-run as a suite. It is not offered,
because anchors are coupled to the code's current *text* while tests are coupled to its *behaviour*, so the
two decay apart. Measured on rp-stack's own campaign: of 8 load-bearing mutations from tasks two weeks old,
**5 no longer matched anything**. Worse than decay, one surviving anchor (`max_tokens=1`) had come to match
**only a docstring** -- prose describing behaviour that had since been removed. A persistent mutation would
have passed its own uniqueness guard, mutated a comment, reddened nothing, and reported *"this behaviour has
no killing mutation"*: a false alarm indistinguishable from a real finding. A stale mutation file is worse
than no mutation file.

## What it refuses, and why each guard exists

`count == 1` alone is not enough, so there are four guards. Every one of them refuses that mutation loudly,
names the offending edit, and lets the rest of the sweep run.

* **Each edit's `old` must occur exactly once** in its file -- *every* edit, with no privileged first one.
  Edits are applied to an in-memory buffer in declaration order and each is counted against the buffer as
  it will actually be patched, so a later edit whose anchor became ambiguous is caught as well. A
  `replace(old, new, 1)` caps the substitutions but never asserts there was one to make; it will silently
  patch whichever occurrence comes first and report a confident result about the wrong line.
* **`new` must differ from `old`** -- otherwise it is a no-op by construction.
* **After applying, the content must actually differ from the tree.** This is the backstop that catches what
  the other two do not, including two edits that cancel out. A mutation that leaves the tree byte-identical
  and reports "reddened nothing" is the worst output this tool can produce, being indistinguishable from a
  real finding.
* **An anchor sitting in a comment or docstring is refused.** The heuristic is crude and stated: a `#`
  earlier on the match's own line, an anchor that is itself a `#` comment, or an odd number of `"""`/`'''`
  before the match. It catches the `max_tokens=1` case above. It misses `//` and `/* */`, and it can
  false-positive on a file whose triple quotes are unbalanced by a raw string -- in which case pick a
  different anchor, which costs one line of a scratch file.

## Classifying a kill

Read from pytest's `--tb=line` summary, one line per failure, and beware two traps that were both measured.

**Strip ANSI first.** With `FORCE_COLOR` set, the line really begins `\x1b[31mFAILED`, and escape codes sit
*inside* the test id too, so stripping must come before the id is extracted. CO and a worker once ran the
same harness over the same mutations and got 0 red and 6 red purely from this. `git mutate` strips
`\x1b\[[0-9;]*m` from every line and also sets `NO_COLOR=1` for the child; the parse depends on neither.

**Do not classify on the string `AssertionError`.** pytest *rewrites* assertions, so a genuine assertion
failure usually carries no exception name at all:

```
FAILED ...::test_the_walk_interleaves  - assert [244, 331, 721] == [244, 331, 434]
FAILED ...::test_the_anchor_is_ordered - AssertionError: render must greet by name
FAILED ...::test_it_refuses            - Failed: DID NOT RAISE <class 'ValueError'>
ERROR  tests/test_claims.py            - NameError: name 'undefined_label' is not defined
```

The first three are assertion kills; only the last is an error kill. The rule: on the text after `" - "`, a
leading `assert`, `AssertionError:` or pytest's own `Failed:` is an **assertion** kill; a named exception is
an **error** kill; an `ERROR` line is always an error kill, since a collection failure means the tests never
ran. Anything else is reported as **unclassifiable** rather than being folded silently into either bucket.
Blind spots: a helper that raises its own exception type to signal a failed expectation reads as an error
kill, and an assertion message beginning with something exception-shaped reads as an assertion kill. Both
are visible in the reported message text.

**Trap three: other ecosystems name their assertion failure something else.** JUnit 5 and AssertJ throw
`AssertionFailedError`, which does not contain the string `AssertionError` and *does* end in `Error` -- so the
named-exception rule claims it and **every** Java assertion kill reports as an error kill. Not one case
slandered, all of them. `--env` selects the vocabulary:

| `--env` | adds |
|---|---|
| `pytest` (default) | -- |
| `mvn` | `AssertionFailedError` (JUnit 5 / opentest4j), `ComparisonFailure` (JUnit 4), `MultipleFailuresError` (`assertAll`), `Expecting` (AssertJ) |
| `go` | `Error Trace:`, `Not equal:`, `expected:` |
| `rust` | `assertion` |
| `dotnet` | `AssertionException`, `EqualException`, `Xunit.Sdk` |

`assert`, `AssertionError:` and `Failed:` stay in every environment, being near-universal. When a language
names it something else again, `--assertion-pattern <regex>` marks a message as an assertion kill without
needing a preset.

**`--env mvn` also changes where the verdict is read from.** Surefire and Failsafe print no `FAILED`/`ERROR`
summary lines at all -- the per-test outcome exists only in `target/surefire-reports/TEST-*.xml`. Reading the
console log therefore finds nothing to classify and reports *every* mutation as "not measured", however well
tested the code is. Under `--env mvn` the XML is parsed instead and the console is ignored; `<failure>` and
`<error>` are **not** used to classify, since Surefire files an `AssertionFailedError` under `<error>` --
the exception type is what decides. A test is named by its own `classname`, not its suite's: Surefire reports
a `@Nested` class's tests inside the outer class's suite, so the suite would give them the wrong class.

Four things are set for the child, all load-bearing:

| | why |
|---|---|
| `-p no:randomly` | test order must be identical across mutations or the reddened sets are not comparable; harmless where the plugin is absent |
| `--tb=line` | makes the summary line -- the classification substrate -- exist |
| `-rfE` | pytest's default already includes these report chars; saying it out loud means a repo's own `-r` cannot take the summary away |
| `COLUMNS=1000` | pytest truncates each summary line to the terminal width, and a pipe means 80 columns: a test with a long id loses its failure text entirely, leaving a line nothing can classify |

## The test command

Default: the repo's own gate, found the way `git report` finds it -- the single pytest hook in
`.pre-commit-config.yaml`. Zero or several candidates and the tool refuses rather than guessing, and asks
for `--cmd`.

**The tension.** A narrow test subset is fast but can miss a mutation reddening something outside it, while
running the whole `pre-commit` gate is slow and, worse, not measurable: `ruff` or `basedpyright` failing
reddens the gate while reddening no test, which would print as *"reddened nothing"* -- a broken measurement
wearing a finding's clothes. The resolution is to run the gate's *own* pytest hook with the gate's own
selection (`-m "not slow"` and the like, so nothing is narrowed by this tool), minus `--cov*` (a coverage
floor failing is not a test reddening, and coverage would be paid once per mutation for nothing), plus the
four settings above.

**Stale reports are cleared first under `--env mvn`.** Surefire's XML persists between runs, and a mutation
that fails to compile writes none -- so the classifier would read the *previous* run's passing reports and
score that mutation as a survivor. A false finding is the one output this tool must never produce, so the
report files are deleted before each run, making "no reports" mean "nothing ran" rather than "nothing
failed". Deliberately narrow: `find -type f -path '*/target/surefire-reports/TEST-*.xml' -delete` matches
only the XML the classifier reads, so no directory is ever removed and a repo's own
`docs/target/annual-reports` is untouched. No `rm`, no `-rf`, no `-exec`.

**Per-project defaults live in `.git/info/git-mutate`.** A Java or Go repo should not need the same three
flags on every invocation. Keys are `env`, `cmd`, `assertion_pattern`, `fail_pattern`, `error_pattern`, `timeout`, `fast`, `fast_cmd`, `fast_max` and `baseline` (`on` or `off`); an explicit flag
always beats the file, and an unknown key warns rather than being ignored:

```
env = mvn
cmd = cd phase1 && mvn -B test -Dtest=SerdeTimerTest
timeout = 600
```

`.git/info/` is deliberate: per-clone, never-committed git state. The same reasoning that keeps a mutations
file out of a commit applies here -- this describes how *this checkout* is tested, not what the code does.

For a shell check instead of a test runner, use `--env lines --fail-pattern '^FAIL: '`
with `--cmd 'sh scripts/check_clean_install.sh'`. Each matching line is an assertion failure.
An optional `--error-pattern` recognizes error failures; `--assertion-pattern` can override that
classification by matching the message. Named regex groups `id` and `msg` supply those fields,
each falling back to the whole line. A nonzero exit with no matching output is not measured.
This mode cannot count executed checks and always disables the fast tier. See `git mutate -h`
for pattern precedence and a structured-message example.

**A baseline run comes first.** If the unmutated suite errors, the sweep refuses: nothing is measurable when
the suite does not even import, since every mutation would look like a kill. If the unmutated suite merely
has failing tests, they are named loudly and excluded from every mutation's kills -- a test already red
cannot be a kill. And if the unmutated suite exits non-zero while matching no line the classifier
recognises at all, the sweep refuses too, naming the command and pointing at `--cmd`: that is not "no
pre-existing failures", it is a suite this pytest-shaped classifier cannot read, and every mutation
afterwards would be unmeasurable.

### Skipping the baseline

Before the first mutation the unmutated suite runs once. A test already failing there would go red under every
mutation, so it is excluded from the kills; a suite that errors, or that ran no test, is refused. When the
suite is already known to pass -- CI has just tested the same tree, and fails the build when a test fails --
that run repeats one that just happened. `--no-baseline`, or `baseline = off` in the project configuration,
skips it. The cost is said in the header: a test that does fail is then credited as a kill of every mutation
it reddens, so it is safe only where something else stops a red suite from passing.

## The fast tier: narrowing that cannot invent a kill

A sweep is one full test run per mutation, plus a baseline, so its cost is `(n + 1) x suite`. The obvious
saving -- run only the tests that could plausibly notice -- is also the obvious way to manufacture a false
finding: a subset that misses the reddening prints *"reddened nothing"*, which is exactly the output this
tool exists to prevent.

What makes narrowing safe here is an asymmetry in the verdicts themselves. **A kill is monotone.** Running
more tests can add reddened tests; it can never remove one. So if a subset already contains one assertion
kill, the full suite's verdict is provably the same `killed` -- only the row list is shorter. The verdicts
that require completeness are `survived` and `error-only`, and those are precisely the findings.

So the tier short-circuits in one direction only:

| subset result | what happens |
|---|---|
| at least one assertion kill | verdict is `killed`, full suite not run |
| no assertion kill | full unnarrowed suite |
| a line the classifier cannot read (`U`) | full unnarrowed suite |
| a compile failure | full unnarrowed suite |

Every **finding** therefore still comes from a complete run. A badly chosen subset costs time, never
correctness -- which is what lets the subset be chosen by a heuristic at all.

**A hinted mutation runs its own tests; the others, the sweep's killers.** A mutation that names the tests it
expects to fail (see below) runs just those first. One that names none runs the tests that have killed so far:
mutations in a real sweep cluster, written against one behaviour, so the same handful of tests kills most of
them. No coverage instrumentation, no dependency graph, no plugin -- the sweep learns its own subset as it
goes, and the set is capped (`--fast-max`, default 25) so it stays quick. The killers are not added to a
hinted set: they would make every later mutation rerun each of them, a slow one included, when its own test
settles it.

**A test that fails only in isolation would be a false kill.** Shared module state, ordering, a fixture
another test primed -- run alone, such a test is red for reasons that have nothing to do with the mutation,
and crediting it would swallow a survivor. So each test is priced once against a *clean* tree, run as the tier
runs it, and whatever is red there is excluded, exactly as the full baseline is. The hinted tests are priced
together before the first mutation; any other test, the first time a candidate set includes it. A test is
priced in the company it had then, not in every set it later joins: pricing each set instead cost a clean run
for every new set, and ran a slow killer twice for every mutation after it. Note the direction of this
failure: it hides a finding rather than inventing one, which is still wrong, and it is the reason the guard is
not optional.

**It turns itself off, loudly, rather than guess.** Appending test ids to `pytest tests/` runs all of
`tests/` *and* the ids -- slower than the full run it replaced. So the resolved command is parsed, and the
tier stays off, with a printed reason, whenever ids cannot simply be appended: an `--env` other than
pytest or mvn, a command that is not pytest-shaped, one that already names its own paths, or an option the
parser cannot prove is not a value. `--fast-cmd '<cmd> {}'` drives it manually; `--no-fast` disables it.

**Under `--env mvn` the subset is a Surefire selection.** The ids become `-Dtest=Cls#method,...` with
`-Dsurefire.failIfNoSpecifiedTests=false`, appended to the command's last command, which must be the `mvn`
run whose tests it narrows: `(cd lib && mvn install) && cd app && mvn test` narrows `app`'s tests, where
`mvn test && ./report` would hand the selection to the report, and the tier stays off. It stays off too when
that `mvn` runs no test phase, or already selects tests with `-Dtest`. Surefire cannot select one
parametrized case, so `Cls::m(int)[1]` selects `Cls#m`; a `@Nested` class is selected as `Cls$In#m`. With
`--fast-cmd`, the `{}` takes the same selection, so `--fast-cmd 'mvn test -Dtest={}'` is a whole template.

One consequence worth knowing: `--timeout` bounds a single run, and an escalating mutation makes two, so a
mutation that escalates can take up to twice the timeout in wall clock (three times if its kill set is being
priced that iteration).


### Telling it what you expect to fail

A `[[mutation]]` may carry the ids you expect this mutation to redden. The fast tier runs just those
first:

```toml
[[mutation]]
name = "history-never-sent"
tests = ["tests/test_claims.py::test_history_is_sent"]
file = "src/autorp/claims.py"
old = '''        "history": _history_anchor(played),'''
new = '''        "history": [],'''
```

It is a **hint, never a filter.** It changes only which tests run first. A hint that reddens nothing
falls through to the full suite like any other subset, so a wrong or stale one costs time and never a
verdict -- the same asymmetry the tier rests on everywhere else. Dropping every `tests` line from a
mutations file changes no result, only the wall clock.

What it buys is a narrow run for every mutation, the first included. Without a hint the tier has nothing
primed yet, so mutation 1 always pays a full run, and later ones run every test that has killed so far; with
one, each is settled by its own test. On a clustered eight-mutation sweep over a four-second suite: 40s
unhinted with `--no-fast`, 12s with the tier priming itself, 9s with every mutation hinted.

One sharp edge, which is why a bad hint is reported rather than ignored: **pytest collects nothing at
all when any id fails to match** -- it exits 4 and drops the valid ids alongside the bad one. A single
renamed test therefore disables the tier for that mutation, and the only symptom would be a sweep that
is quietly slower than it should be. So the sweep collects those and says so at the end, naming each
mutation. The verdicts remain sound; the hint does not.


**It also checks your expectation.** If a test you named does not fail, the sweep says so under
`EXPECTATIONS NOT MET`:

```
== EXPECTATIONS NOT MET -- a test you named did not fail ==
  hint-was-wrong: expected 'tests/test_mod.py::test_score_of_zero' to fail; it passed.
```

The case worth having is when the mutation is killed *anyway*, by a different test. Then the report
reads `killed by assertion`, names a test that is not the one you named, and the sweep exits 0 -- so
"I thought `test_x` covered this, and actually `test_y` does" is invisible unless it is said. A hint
that reddens only by error does not count as met either, and says so.

A hint names everything its runner selects for it. A bare id for a parametrized test --
`tests/test_mod.py::test_score` where the suite runs `test_score[zero]`, `test_score[one]` -- names every
case of it; a class or module names every test in it; a directory, every test under it. For Surefire,
`Mod::testScore` owns the `Mod::testScore(int)[1]` that JUnit 5 reports, and `Mod` the tests of its
`@Nested` classes, which are named after the class that holds them: `Mod$Refunds::testPartial`. The
expectation is met when
**any** of those fails by assertion, whatever the others did: *this test defends the behaviour*. Only
failures are visible to the sweep, so *every case failed* could not be checked anyway; to expect a
particular case, name it -- `test_score[zero]` matches only itself. The match stops at a boundary
(`[`, `::`, `/`, `(`, `$`), so `test_score` never claims `test_scorecard[...]`, nor `tests` claim
`tests_more/`. When nothing a hint names failed by assertion but some errored, the line names the ones
that errored.

A hint that was **already red without the mutation** -- before any mutation, or on the clean tree as the
fast tier ran it -- is neither met nor unmet. Its failure is excluded from the measurement, so its
silence proves nothing either way. It is listed apart, and counted apart:

```
== EXPECTATIONS NOT CHECKED -- a test you named was red without the mutation ==
  hint-was-red: 'tests/test_mod.py::test_half' could not be checked -- [1] already failed before any mutation; nothing else it names failed.
```

This never changes a verdict or an exit status. *This behaviour is undefended* and *your guess about
which test defends it was wrong* are different claims; folding the second into the first would make a
clean sweep unreadable in exactly the way a score does.


## The tree, and saying so

The snapshot is taken **by the tool, immediately before it mutates, from the tree it is about to change.** A
snapshot populated earlier by something else would silently revert any legitimate edit made since: a
data-loss bug wearing a safety mechanism's clothing.

Restore happens on every exit path -- normal, non-zero, timeout, `^C`, `SIGTERM` -- and restores **every**
file snapshotted during the sweep, not only the ones the current mutation touched, so a mutation that died
mid-write is cleaned up too. Each restored file is verified with `cmp`. There is **no `git checkout`
anywhere**: the tree may hold uncommitted work, and a sweep must preserve it byte-for-byte.

While a mutation is applied the tree really is modified and the gate really is red, so a sweep announces
itself three ways: a lock directory at `.git/git-mutate.lock` (holding the pid, the snapshot and its
manifest), a banner on stderr, and an untracked `MUTATION-SWEEP-IN-PROGRESS` marker at the repo root.
**Do not gitignore that marker** -- its whole job is to be glaring in `git status`, so that anything
sampling the repo mid-sweep sees a measurement in flight instead of concluding a mutation was left behind.
A second concurrent sweep in the same repo refuses rather than interleaving.

A sweep killed with `SIGKILL` cannot restore itself; nothing else leaves a mutated tree. The next sweep
detects the stale lock and refuses, naming the files that may still be mutated and pointing at
`git mutate --recover`, which restores them from that snapshot and `cmp`-verifies. Recovery is never
automatic, for the same reason the snapshot is never inherited.

## Reporting and exit status

One line per mutation, then findings first: a mutation that reddened nothing, then one reddened only by
error, then anything not measured, then the kills, each with the specific test names. **No percentage and no
score:** *"killed 9/10"* invites chasing a number, while *"this mutation reddened nothing"* and *"this
mutation reddened 3, all by NameError"* invite thought.

| exit | meaning |
|---|---|
| 0 | every selected mutation was measured and killed by at least one assertion |
| 1 | usage or environment error -- nothing was measured |
| 2 | **findings**: a mutation reddened nothing, or was reddened only by errors |
| 3 | **not measured**: a mutation was refused, timed out, **failed to compile**, produced an unclassifiable line, or failed while matching nothing the classifier recognises at all |
| 4 | restore verification failed -- the tree may still be mutated |
| 130 | interrupted; the tree was restored |

Precedence when several apply is 4 > 3 > 2. A survivor is a *finding*, never a tool failure: conflating the
two would make the tool useless in a pipeline.

**A mutation that does not compile is "not measured", and says so in the compiler's words:**

```
wont-compile: NOT MEASURED -- error: compilation failed, so the tests never ran
              against this mutation (Unresolved compilation problem)
```

In a compiled language this is common, and the two obvious alternatives are both wrong. *"Reddened nothing"*
blames the tests for a mutation they were never shown; an error kill implies a test ran and threw. Neither
happened -- the build stopped first, so nothing was learned about the tests either way, which is precisely
what "not measured" already means. Scoring it as a **finding** would be worse than imprecise: it would train
readers to skim past findings in exactly the repos where mutations most often fail to build.

**An unclassifiable line now names itself**, since the cause is nearly always a missing `" - <message>"`
suffix or an assertion type the current `--env` does not know -- both obvious on sight, invisible from a
count alone.

**The implementation is python3 (3.11+, standard library only).** It began as bash, and grew a data model
bash had nowhere to put: a ten-field per-mutation record emulated in sidecar files, ~116 `awk`/`sed`/`grep`
invocations doing work a language with values does natively, and the three most delicate operations --
parsing literal multi-line anchors, counting and replacing a literal multi-line substring, and classifying
the summary line -- already living in embedded `python3` heredocs, because `sed`/`grep` cannot do them
without quoting the anchor, which is exactly how a previous harness came to print `ANCHOR 0x -- skipped`
for every mutation.

`git-mutate-bash` is that earlier implementation, kept as a reference. Both pass the same suite, byte for
byte, on the same fixtures -- the tests are written against the CLI (stdout, stderr, exit status, tree
state), never against internals, which is what made the conversion checkable rather than hopeful. Run
`tests/test-git-mutate.sh` to exercise either; `GIT_MUTATE_BIN=./git-mutate-bash tests/test-git-mutate.sh`
picks the other one.

**Cached bytecode is invalidated on every write.** CPython validates a `.pyc` against its source's
`(mtime, size)`. A mutation like `A = 1` -> `A = 2` preserves the size, and a sweep is fast enough --
especially with the fast tier -- that the write lands inside the same mtime second as the existing `.pyc`.
The test run then imports the *previous* bytecode and the sweep measures code that is not in the tree.
When the stale bytecode happens to be the unmutated original, the mutation reddens nothing and reports a
false finding, which is the one output this tool must never produce. So the `__pycache__` entry for any
`.py` the sweep rewrites is deleted -- on the restore as well as on the apply, since a stale *mutated*
`.pyc` would otherwise poison the next clean run, including the fast tier's isolation baseline. Scoped to
`.py`: a compiled language rebuilds through its own build tool, which does its own staleness check.

This was a real defect, not a hypothetical: four single-digit constant edits on one file reported each
other's values, differently on each run and in both implementations. `test21` pins it by observation --
each edit must produce its own distinct assertion message -- because pinning the mechanism would only
test the fix rather than the property.

# git dispatch

```
git dispatch [--dry-run] [--setup-only | --headless] [--interrupted] [--agent NAME] [--effort LEVEL] [--cwd DIR] <task file> [-- <args...>]
```

In interactive mode, a `--` following the task file introduces arguments for the agent program. For a task whose
Harness is Codex:

```sh
git dispatch context/TASK_x.md -- --sandbox danger-full-access
```

The arguments follow dispatch's own agent flags and precede the positional arguments. On a Codex
resume, they go after `-C <cwd>` and before `<session>`. Claude and Cursor keep `--resume <id>` together,
then receive the extra arguments before the prompt. omp receives them before the message; dispatch
still does not support omp resumes. Arguments remain an array: spaces, quotes, order and duplicates
are preserved. OpenCode reserves its permission, session, workspace, model and output flags for dispatch. The normal `exec:` line and `--dry-run` show
them with the same shell quoting as the rest of the command.

`git dispatch -- <task>` still ends dispatch's options before the task; use
`git dispatch -- <task> -- <args...>` to do both. `<task> --` with no arguments adds nothing.
Without a trailing `--`, the command is unchanged, and two task files are still refused.

Takes a task file that CO wrote, sets up that task's checkout, and execs its worker, which takes over the
terminal. One task gets one worktree of one repo, placed beside the repo's main checkout in the **project
root**: `rp-stack/terea@failed-call`, on branch `task/failed-call`. Several workers can then run at once,
and CO merges their branches one at a time.

```
~/workspace/rp-stack/                 project root (a git repo itself, ignoring /*@*/)
    terea/                            main checkout; the task file is terea/context/TASK_<name>.md
    terea@failed-call/                the task's worktree, on task/failed-call
```

The project root is the directory that contains the main checkout. A repo that does not sit in a
dedicated project directory can name another one with `dispatch.root` (below).

**What it reads from the task file**, only from the header (line 3 to the first blank line). The body is
never read, because a task file that describes the format quotes a header of its own:

```
**Status: Pending**                                  line 3; Pending or Returned (In Progress: --interrupted)
**Implementer: <display name>**                      exact configured display name on resume
**Harness: claude-code**                             or "codex", "omp", "cursor", "opencode", or "unassigned"; omp cannot resume
**Implementer Session ID: 82ea4726-...**             OpenCode uses ses_<id>; "unassigned" starts a session
**Checkout: terea@failed-call**                      <repo>@<slug>
```

On resume, dispatch looks for an exact match between `Implementer` and a configured model's display name.

`Checkout: <repo>@<slug>` names the worktree. `<repo>` is the directory name of the repo's main checkout, and
it has to be the repo the task file is in. The worktree is `<project root>/<repo>@<slug>` on
`task/<slug>`. The task file stays in the main checkout's `context/` unless
`dispatch.moveTask` moves it into the checkout (below). A new headless session records its identity there. A path to
it through any checkout resolves the same way, since the main checkout comes from the repository's common
git dir (and, for a submodule, from its `core.worktree`).

**What it runs**

| Session ID    | Runs                                                                                     |
| :------------ | :--------------------------------------------------------------------------------------- |
| `unassigned`  | `claude --effort high 'Task: terea/context/TASK_<name>.md'`                              |
|               | `codex -c model_reasoning_effort="high" 'Task: ...'` (with `--agent codex`)             |
|               | `omp 'Task: ...'` (with `--agent omp` or `Harness: omp`; no effort, no resume)          |
|               | `agent 'Task: ...'` (with `--agent cursor` or `Harness: cursor`; no effort)             |
|               | `opencode <checkout> -s <id> --prompt 'Task: ...'` (with `--agent opencode`) |
| `ses_<id>`    | `opencode <checkout> -s <id> --prompt 'Follow-up task: ...'` |
| a UUID        | `claude --effort high --resume <id> 'Follow-up task: terea/context/TASK_<name>.md'`      |
|               | `codex resume -c model_reasoning_effort="high" -C <project root> <id> 'Follow-up task: ...'` |
|               | `agent --resume <id> 'Follow-up task: ...'` (cursor; its program is `agent`)            |
| session ID + a report | the same, with `'Continue task: terea/context/TASK_<name>.md - read it from the end.'` |
| In Progress + `--interrupted` | the same, with `'Continue task: … - your session was interrupted (reboot or crash). …'` |

**Three messages, for three situations.** With no session, it is a new task for a new worker (`Task:`).
With a session and no report, it is a new task CO routed to an existing worker (`Follow-up task:`). With a
session and a report already in the file, it is *the same task continued*, for example a `Blocked` task CO
answered and set back to `Pending`, or a `Returned` one. That worker has the task in context already, and
what is new is at the end (`Continue task: … - read it from the end.`). A fourth, for an `In Progress` task resumed
with `--interrupted`, tells the worker its own session was cut off (below).

A report is a line that is exactly `## Report` or `## Report <n>` (trailing blanks allowed), at column 0,
after the header, and **outside a fenced code block**. A spec quotes the headings it asks for, and it does
so in a fence. A fence opens with three or more `` ` `` or `~`, indented up to three spaces. It closes on a
run of the same character that is at least as long and has nothing after it. An unclosed fence runs to the
end of the file, as in Markdown, and git dispatch says so on stderr instead of silently finding no report.
`## Reporting`, `### Report`, ` ## Report` (indented) and `## Report 2b` are not reports. A `Returned` task
with no report gets `Follow-up task:`: the report alone decides, and the status plays no part.

**Claude and Codex default to `high`.** The worker acts on its message the moment it starts, so
there is no chance to notice a session running at `max` or `low` before it has spent the task that way.
Leaving the level to the agent's own settings would make it whatever was last configured.
`--effort LEVEL` picks another level, for a new session and a resume alike, and it is translated per
agent: Claude's `--effort <level>`, or Codex's `-c model_reasoning_effort="<level>"` (Codex has no flag; the
value is a TOML string). The level is checked against the agent that will run, before any change. Claude
takes `low`, `medium`, `high`, `xhigh`, `max` (from `claude --help`). Codex takes those or `ultra` (from
its config reference, which adds that "available levels depend on the model"). Anything else is refused,
including a typo, a different case, and `ultra` for Claude. omp and cursor take no effort level at all:
nothing is passed to either, and an explicit `--effort` with one of them is refused rather than silently
dropped. Cursor's CLI has no effort flag; effort is a parameter of a model name, and the model is not
chosen here. OpenCode uses the model default unless an explicit `--effort` selects one of the
configured model's `efforts`.

**OpenCode 2.x** starts in the task checkout. Dispatch chooses a fresh `ses_` ID and writes it and
`Harness: opencode` to the task before launch. For a configured model it also records the implementer.
Dry-run shows the proposed ID in the argv. Setup-only records the ID it prints for the handoff.
OpenCode permissions live in the repository's `opencode.json`. On resume, OpenCode can restore the
session's original location, so dispatch gives it the absolute path of the follow-up task.

**Resuming a session.** An exact configured `Implementer` selects the model and its program. A
present, assigned `Harness` must agree, and an explicit `--agent` must name that same model.
For other implementers, `Harness` selects the program. `claude-code` resumes with `claude --resume`,
`codex` with `codex resume`, `cursor` with `agent --resume`, and `opencode` with `opencode -s`. Any other Harness (such as `agy`) is
refused by name: *"cannot be resumed from the command line; resume it in agy, or dispatch a new session"*.
Without a matching model, resuming a session with a missing or unassigned Harness requires a program:
add the line, or pass `--agent`.
`--agent` contradicting a present Harness is refused. omp starts a session (`omp 'Task: …'`) but git
dispatch cannot resume one, so a session ID with `Harness: omp` is refused: resume it in omp itself, or set
the ID to `unassigned` to start a new omp session.

**Resuming an interrupted worker.** A reboot or crash can kill a worker mid-task, leaving its task
`In Progress` with its session ID and its checkout intact. `git dispatch --interrupted <task>` resumes that
session exactly as it would a `Returned` one: the same checkout, reused as it is; the same model, Harness
and `--agent` rules; the same cwd. The message is the continuation one, saying what happened:

```
Continue task: terea/context/TASK_<name>.md - your session was interrupted (reboot or crash). Read it from
the end, and re-check anything that was running when it stopped.
```

`--interrupted` is required, because a worker that is still running must not be resumed: two processes in
one session corrupt it. Dispatch cannot tell reliably whether the worker is gone. Claude and Codex can start
a session without its ID in the command line, and Codex keeps no record of which
process holds a session, so a process check would miss exactly the common case. A check that can be
wrong is worse than the operator's word, so the flag is that word. Without it, an `In Progress` task is
refused with that reason. With it, dispatch still refuses:

- an `In Progress` task with `Implementer Session ID: unassigned` (flag or not): there is nothing to resume;
- a missing checkout: dispatch would otherwise create a new, empty one where the worker's work should be;
- a Harness that cannot resume (omp), headless or not;
- any other status: `--interrupted` on a `Pending` or `Returned` task is refused, not ignored.

With `dispatch.trackTask`, an interrupted resume commits nothing: the worker's own uncommitted edits to its
task file are not a return, and they stay as the worker left them. `--dry-run`, `--setup-only` and
`--headless` work as they do for any resume.

A new session (no session ID) starts the Harness's program if one is named, otherwise `claude`. `--agent`
picks the program when there is no Harness, and must agree with one that is there. OpenCode accepts session IDs starting with `ses`. Other harnesses require a UUID. Other text would reach `claude --resume` as a picker
search term, or as an option if it starts with `-`.

**The checkout.** If the worktree is absent, it runs `git worktree add <root>/<repo>@<slug> -b task/<slug>
<default branch>`. The start point is the local branch as it stands: `git config dispatch.defaultBranch` if
set, else the branch `origin/HEAD` names, else whichever one of `main` and `master` exists. It is never
`origin`'s copy and never the main checkout's current branch. A worktree that already exists on `task/<slug>`
is reused without rebase or cleanup; `dispatch.trackTask` may commit task notes (below). It refuses, and names the cause, when:
`task/<slug>` exists without its worktree, the branch is checked out somewhere else, the path holds
something that is not the task's worktree, the worktree is on another branch, or it is registered but
missing on disk.

**Validation runs before the first change.** Status, header, Checkout, repo, session ID, agent on `PATH`,
`dispatch.root`, checkout state and default branch are all settled before `git worktree add`. Every refusal
exits 1 and names the task file line or the path that was wrong (a usage error exits 2). `--dry-run` prints
the same steps (the project root and whether it came from `dispatch.root` or the default, the worktree
command, the exact argv as `printf %q` would quote it, and the cwd) and changes nothing. A set
`GIT_DIR`, `GIT_WORK_TREE`, `GIT_COMMON_DIR` or `GIT_INDEX_FILE` is refused: it would point every git command,
the agent's included, at a repository the task file did not name.

## Headless dispatch

Use `--headless` to run one Claude Code, Codex or OpenCode turn from a shell without a terminal.
For Claude Code and Codex, set the permission key in the task repository or your global Git config.

```sh
git config dispatch.headless.claudePermissionMode acceptEdits
git config dispatch.headless.codexSandbox workspace-write
git dispatch --dry-run --headless --agent codex context/TASK_x.md
git dispatch --headless --agent codex context/TASK_x.md
```

The preview prints the log path, permission settings, cwd and shell-quoted command.
Dispatch uses the usual checkout, prompt, effort and configured model environment. It adds one
line asking an unattended worker to put any blocking question in its task report and stop.
Claude runs with `-p --verbose --output-format stream-json`. Codex runs with `exec --json`
and receives the sandbox on `exec`, including for `exec resume`. Each
`dispatch.headless.codexConfig` value becomes a separate `-c key=value` argument.

OpenCode runs `opencode run -s <id> --format json` in the checkout. Its noninteractive runner
rejects permission requests governed by an `ask` rule and lets the model continue. The raw JSONL
includes tool outcomes. The sibling `-last.txt` file contains the final assistant text.

**Headless Codex starts in the task's checkout,** not the project root. `codex exec` refuses to start
outside a git repository (`Not inside a trusted directory and --skip-git-repo-check was not specified`),
and the project root usually is not one. Dispatch passes `exec -C <checkout>` and starts the process
there, for a new session and `exec resume` alike, and never `--skip-git-repo-check`. `--cwd DIR` still
names the directory, and `-C` follows it. The prompt names the task file from there: `context/TASK_<name>.md`
when it is in the checkout (`dispatch.moveTask`, `dispatch.trackTask`), its absolute path otherwise. One
more line says where the worker starts and that paths given from the dispatch root resolve against it, so
a worker told to work in `<repo>@<slug>` knows it is already there. Interactive Codex is unchanged.

The start directory is Codex's writable workspace. With `workspace-write`, dispatch adds an
`--add-dir` for each thing a worker started there must write but could not. One is the checkout's own
git directory (`<main>/.git/worktrees/<name>`), which Codex keeps read-only even inside a configured
writable root. The other is the task file's directory, when the task file is outside the checkout. A
`read-only` sandbox gets neither. The common git directory (objects, refs, hooks) is still yours to grant,
below. Before a new worktree exists, the preview names the git directory git will give it; should git
choose another name, dispatch passes the real one and prints the corrected command.

Headless Claude and Codex require an explicit permission setting and reject bypass modes, including
`bypassPermissions` and `danger-full-access`. Use Git config and the harness's own settings
for permissions. Omp, Cursor and `--setup-only` are unsupported in headless mode.

The worker's stdout streams to `<checkout>/claude-tmp/dispatch/<UTC timestamp>-<slug>.jsonl`.
Stderr stays on the calling shell. Dispatch checks each output path with `git check-ignore` in the
checkout and warns if Git would show it. To see which rule matched, run
`git -C <checkout> check-ignore -v -- claude-tmp/dispatch/<log filename>`.
The sibling `…-last.txt` holds the final message. Dispatch prints its first five lines and
exits with the worker's exit code. A worker can report a blocked task and still exit zero.

Dispatch uses Python 3 to read session events. For a new Claude or Codex session it writes the UUID and harness
to the task header when the ID arrives, along with the display name for a configured model.
If the stream has no valid ID, dispatch warns and leaves the header alone.
To continue in a terminal, run `claude --resume <id>`, `codex resume <id>` or `opencode -s <id>` from the printed cwd.
A later `git dispatch <task>` on a Pending or Returned task (or `--interrupted` on an In Progress one)
also restores its configured model environment and sends the usual follow-up or continuation prompt.

### Permissions for worktree commits

Tested on Linux with Codex 0.172.0 and Claude Code 2.1.332, using linked scratch worktrees.
Codex with plain `workspace-write` failed at `<main>/.git/worktrees/<checkout>/index.lock` with
`Read-only file system`. Grant the common Git directory as an extra writable root; dispatch adds the
checkout's own git directory (above), and with both the worker commits on its branch.
Find the absolute path with `git rev-parse --path-format=absolute --git-common-dir` in the repository.

```sh
git config --add dispatch.headless.codexConfig \
  'sandbox_workspace_write.writable_roots=["/absolute/path/to/main/.git"]'
```

A scratch pre-commit hook that wrote outside those roots failed at its cache file with
`Read-only file system`. Adding the cache directory to the **same array** let the resumed
worker complete the commit. With Codex started **inside the linked worktree**, the
common-directory grant alone still left `index.lock` read-only: Codex protects the
workspace's own git directory even inside a granted root. Naming that directory itself
(`<main>/.git/worktrees/<checkout>`) as a writable root lifted it, which is why dispatch adds it.

Claude's `acceptEdits` run reported `This command requires approval` for
`git commit --allow-empty -m probe`. Adding `Bash(git commit --allow-empty -m probe)` to
`permissions.allow` in the scratch project's Claude settings let the same session commit on
resume. Use an allow rule matching the Git commands your worker is expected to run.

## Configured models

Use `dispatch.model.<name>` to give an existing harness a model-specific environment.
For example, to run Claude Code against a local llama.cpp server:

```sh
git config --global dispatch.model.local.harness claude-code
git config --global dispatch.model.local.implementer '<display name>'
git config --global dispatch.model.local.server '<url>'
git config --global dispatch.model.local.server-model '<model>'
git config --global --add dispatch.model.local.env 'ANTHROPIC_AUTH_TOKEN=<token>'
git config --global --add dispatch.model.local.env 'CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1'
git dispatch --agent local context/TASK_x.md
```

The token supplies separate credentials for the local server. Model names start with a letter or
digit and may also contain dots, underscores and hyphens. Built-in agent names are reserved.
Each model needs a supported harness and a unique, single-line implementer display name.
Use repository-local config to add models or override settings. For repeated environment keys,
the last assignment in Git config order wins. Values are literal, including spaces and equals signs.

Set `server` and `server-model` together to read settings on every start, resume, and preview.
Dispatch uses Python 3 and curl to query `GET <url>/v1/models` with a five-second timeout and
match the exact model ID. For Claude Code, it supplies the URL as `ANTHROPIC_BASE_URL` and the ID as both
`ANTHROPIC_MODEL` and `ANTHROPIC_DEFAULT_HAIKU_MODEL`. Explicit `env` assignments take
precedence for each variable.

For a router, dispatch reads the selected entry's `status.args`, including for an unloaded model.
With fixed, split slots, `--ctx-size 262144 --parallel 2` gives 131072 tokens per request.
Unified KV shares the pool. Dispatch accounts for a per-slot cap and a reported training limit.
For a plain single-model server it reads `default_generation_settings.n_ctx` from `GET /props`
directly. For Claude Code, pin an unavailable context with `CLAUDE_CODE_MAX_CONTEXT_TOKENS` in `env`.
Dispatch still requires a reachable server and a listed model. Current llama.cpp enables Jinja
by default, so omitting `--jinja` needs no warning.
[llama.cpp server documentation](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)

For an OpenCode worker using a local OpenAI-compatible model:

```sh
git config dispatch.model.local.harness opencode
git config dispatch.model.local.implementer '<display name>'
git config dispatch.model.local.server '<url>'
git config dispatch.model.local.server-model '<model>'
git config dispatch.model.local.efforts xhigh,medium,low
git dispatch --agent local --effort medium context/TASK_x.md
```

Dispatch generates a native OpenCode provider named `dispatch-<name>` in `OPENCODE_CONFIG_CONTENT`,
with base URL `<url>/v1` and the probed context limit. It passes `--standalone` so the server that
reads this configuration inherits the worker's environment. An explicit `OPENCODE_CONFIG_CONTENT`
in the model's `env` supplies the provider configuration and must define the same provider and model
IDs. Dispatch still checks the server's model list and masks the explicit JSON in previews.

The optional comma-separated `efforts` lists the levels the model accepts. The same list populates
`capabilities.reasoning.effort` in the generated model. For interactive starts and resumes, dispatch sets
the top-level `model` in `OPENCODE_CONFIG_CONTENT` and passes `--standalone`. The example sets
`"model":"dispatch-local/<model>#medium"`. Omitting `--effort` leaves off the variant suffix.
This sets the TUI default. OpenCode 2.4.3 can fall back to another model on startup and gives a
saved session's model and variant priority on resume.
Headless `opencode run` receives the selection through its `-m` flag, including on resume.
Bare `--agent opencode` and models with no listed levels refuse explicit effort. To use an existing
provider, set `dispatch.model.<name>.opencode-model` to `<provider>/<model>` and omit both server keys.

Add this instruction to the repository's worker rules: **If `GIT_DISPATCH_IMPLEMENTER` is set,
write its value verbatim as `Implementer` in the task header.** Dispatch supplies this variable
from the model's configured display name. On resume, the same header selects the current settings
for that model without `--agent`. A configured `--agent` on resume requires a matching header.

Both `--dry-run` and `--setup-only` show the model name and its environment assignments. They mask
values whose variable names contain TOKEN, KEY or SECRET, regardless of case. Derived assignments
identify the server. A separate server-context line shows the calculated token count when used.

## `--setup-only`

Use `git dispatch --setup-only <task file>` from an already-running worker to prepare the
checkout and task file, then continue in that session. It performs all normal validation
(including checking the selected agent on `PATH`), worktree creation or reuse, and the configured
`dispatch.moveTask` move/link sequence or `dispatch.trackTask` commit. It exits 0 before changing to the agent's cwd or executing
it. Validation and setup failures exit non-zero, with the same cause and recovery instructions.

After successful setup it prints these stable, line-oriented fields on stdout:

```text
git-dispatch: checkout: <root>/<repo>@<slug>
git-dispatch: task-path: <root>/<repo>@<slug>/context/TASK_<name>.md
git-dispatch: cwd: <root>
git-dispatch: prompt: Task: <repo>@<slug>/context/TASK_<name>.md
git-dispatch: exec: <shell-quoted agent argv>
```

Match the exact prefixes, and take the remainder of each line as its value. Paths are absolute
and unquoted; `task-path` names the actual task file (in the main checkout when moving is disabled).
The prompt is unquoted and exactly the text normal dispatch would pass, including its choice of
`Task:`, `Follow-up task:` or `Continue task:` and paths relative to `cwd` where applicable.
The `exec` value uses Bash `printf %q` quoting and is informational. Only consume the summary as
successful setup when the command exits 0. `--dry-run --setup-only` prints the planned steps and
these same fields without changing anything; its paths may not yet exist.

## Why most workers start in the project root

A session can be resumed only from where it can be found. Before Claude Code v2.1.223, `claude --resume
<id>` looked only in the current directory's project and its git worktrees. When a Codex session's saved
directory differs from the current one, Codex asks which to use. A follow-up task routed to the same worker
usually builds in a *different* worktree, a new slug, and the old worktree is removed at merge. A worker
started inside its worktree would have no directory to be resumed from. The project root never changes,
so interactive Claude Code, Codex, omp and Cursor start there. Its worktree is a subdirectory of where it started,
and its task file is where CO wrote it.

`codex resume` also gets `-C <project root>`, so that this tool, not a saved setting, picks the directory.
Codex's documentation says `-C` takes precedence over `tui.resume_cwd`, the setting that answers its
"which directory?" prompt. It does not say outright that `-C` also skips the prompt.

**`--cwd DIR`** starts or resumes the agent in `DIR` instead. OpenCode requires its task checkout. It is meant for workers started before this
tool existed, e.g. inside `rp-stack/terea`. The worktree and the agent choice are unchanged. The message
names the task file *from `DIR`* (`Follow-up task: context/TASK_<name>.md` from inside `terea`), or
absolutely when the file is not under `DIR`: a path relative to a directory the agent is not in would point
nowhere.

What starting in the project root means for the agent. The project root is a git repo itself, so an agent
that roots itself at the nearest repo roots itself where it already is. Claude Code loads the `CLAUDE.md`
files above and in the project root at launch. A repo's own `CLAUDE.md` loads only when the agent reads a
file under that repo. Claude's auto memory is keyed by git repository, so every worker started in the
project root shares the project root's memory. Codex treats the nearest `.git` above the cwd as the project
root and reads `AGENTS.md` from there down to the cwd, which here means the project root's only. Cursor's
`agent` uses the current directory as its workspace and reads `AGENTS.md` and `CLAUDE.md` at that project
root. Each of them sees the super-project's git status at startup, not the worktree's.

## `dispatch.root`

Set this when the repo does not sit in a dedicated project directory. The default root is the parent
of the main checkout, so a checkout at `~/workspace/intor` would put worktrees in `~/workspace` and
start every worker there, next to unrelated repos. Naming a root keeps the worktrees and the workers
in a directory of their own:

```
git -C <repo> config dispatch.root <dir>
```

`<dir>` must already exist; git dispatch does not create it. A relative `<dir>` is resolved from the
main checkout, and the root actually used is the physical path. The worktree is then
`<root>/<repo>@<slug>` on `task/<slug>`, and the worker starts in `<root>`. The task file stays in the
main checkout's `context/` (unless `dispatch.moveTask` moves it, below). When that path is not under the
worker's cwd, the message names it absolutely. `--cwd` still chooses the cwd. With the key unset, the root is still the main checkout's
parent: the worktree path, the worker's cwd and the message are unchanged.

The root needs its own instructions file, because a worker starts there and reads that directory's
instructions rather than the repo's. For Claude, a `CLAUDE.md` in `<dir>` should tell the worker to
`cd` into its checkout and read the instructions there.

It is refused, before anything is created, when `<dir>` does not exist, when `<dir>` is the main
checkout or inside it (a worktree nested in its own repo pollutes the checkout), or when
`.git-report-deps` lists a relative path. Those paths resolve from a sibling of the main checkout, so
`git report` would break in a worktree placed somewhere else. A blank line or a comment in that file
is not such a path. `--dry-run` prints the root it would use and whether that came from
`dispatch.root` or the default.

## `dispatch.moveTask`

This section describes the legacy layout when `dispatch.trackTask` is off.

```
git -C <repo> config dispatch.moveTask true
```

With `dispatch.root` set, the task file is usually not below the worker's cwd, so the message names it
absolutely. A worker then goes into the main checkout to read it, and the absolute path
carries the username into whatever the worker quotes. With this key set, the first dispatch **moves** the
task file into its checkout, to `<root>/<repo>@<slug>/context/TASK_<name>.md`, and leaves a **relative**
symlink at the original path. The message names the moved file from the root (`Task:
<repo>@<slug>/context/TASK_<name>.md`), and so do `Follow-up task:` and `Continue task:`. The worker never
leaves the root or its worktree. There is still one file: CO reads and edits it through the link, `ls
context/TASK_*.md` still lists it, and `context/TASK_*` is gitignored in the worktree just as in the main
checkout. The worker is still started in the root. Unset, `false`, or with `dispatch.root` unset, nothing
moves and nothing differs.

The task is always dispatched by its main-checkout path (`git dispatch context/TASK_<name>.md`). A regular
file there is moved, once its worktree exists. The link is made first, under a temporary name; then the file
is renamed into the checkout and the link renamed over the path it left, so one of the two paths holds the
file at every moment. If the link cannot be made, nothing moves. A link there is a task moved before (a
`Returned` re-dispatch, say): it is read through, and nothing moves. These are refused before any change:
a link that points anywhere other than the copy in the checkout its `Checkout:` line names; a dangling link
(the worktree, and the task file with it, is gone); a regular file in the main checkout while the checkout
holds one too (the channel has split, and both paths are named); a destination that already exists, or a
checkout `context/` that is a link; and the checkout's copy named directly. `--dry-run` prints the move and
the link (`from -> to`) and changes nothing.

* **⚠ `git worktree remove` deletes the task file without a warning.** The file is gitignored, so git does
  not count it as untracked, and no `--force` is needed. The link is left dangling. **Archive the task file
  before removing the worktree.** `git collect` (below) refuses to remove a worktree in this state, and
  names the file.
* **⚠ Archiving with `mv` on the link moves the link, not the file.** A `git add` then commits a symlink
  into a worktree. Move the link's target (`realpath context/TASK_<name>.md`) to the archive, then delete
  the link.
* **⚠ `sed -i` and other writers that replace the file turn the link into a copy,** and split the channel
  in two. Edit the target, or use an editor that writes in place. (Claude Code's Edit and Write refuse to
  write through a link, and say so.)

## `dispatch.trackTask` and `--list`

```sh
git -C <repo> config dispatch.root <root>
git -C <repo> config dispatch.trackTask true
# Optional; relative to the repository, default history/tasks:
git -C <repo> config dispatch.archiveDir history/tasks
```

`trackTask` is opt-in and **requires `dispatch.root`**. It implies moving the task, even when
`dispatch.moveTask` is unset or false. Unset or false, existing dispatch and collect behavior is
unchanged. Start with an untracked draft in the main checkout's `context/`. On the first dispatch,
the file is force-added despite ignore rules and committed on `task/<slug>` with message
`Dispatch TASK_<name>`. After the commit succeeds, dispatch removes the original draft and leaves
**no symlink**. The worker receives the worktree's task path.

Commits run normal repository hooks and use the repository's signing configuration. If a hook
refuses or leaves the task uncommitted, dispatch does not start the worker. It removes a new worktree
and branch it created. In an existing worktree, it restores only the task's index entry and removes
the task copy if dispatch created it; the original draft or legacy link remains in place. No worktree
snapshot is made, and other files are never deleted or restored. Hook side effects are left in place
and the refusal says so, including edits to an existing task and any commit already completed before
a post-commit check failed. If rollback itself fails, the error names the task path and what remains.
Do not edit the task concurrently with setup.

For Returned tasks and resumes, from the root use any of:

```sh
git dispatch <repo>@<slug>/context/TASK_<name>.md
git dispatch TASK_<name>.md
git dispatch <slug>
```

Filename and slug lookup also work from a repository checkout using its configured root. Ambiguous
names are refused; use the worktree path. Status and session come from that file's current contents.
Only Pending and Returned are dispatchable, as before. Changed task notes are committed automatically
as `Return TASK_<name>` before resuming; a clean task needs no new commit. This is the recommended
workflow: the reviewer's Returned notes become versioned before the worker starts. Other staged changes
must be committed or unstaged first when a task commit is needed; unrelated working edits stay in place.
Workers should commit their report edits with their work.

When enabling `trackTask` on an existing `moveTask` dispatch, the next dispatch adopts the worktree's
file: it force-adds and commits it, then removes the old link. A refusing hook preserves the legacy
layout. Until adoption, collect continues to protect the untracked task and its main-checkout link.
Adoption on redispatch is recommended so reports become versioned immediately.

Before merging, the reviewer edits the closure report and archives the file **on the task branch**:

```sh
mkdir -p history/tasks
git mv context/TASK_<name>.md history/tasks/TASK_<number>_<name>.md
git commit -m "Archive reviewed task"
git collect <slug>
```

The reviewer chooses the archive filename. `dispatch.archiveDir` changes the directory suggested by
collect's refusal; it must be relative, outside `context`, with no `.` or `..` components. Collect never moves
the file itself. It refuses to merge a branch whose committed tree still contains `context/TASK_*.md`,
even without a worktree. A clean, committed task file does not prevent removing an already-merged
worktree: its contents are safe in Git. Dirty task files still block collection. Collect warns when
the default branch tracks a task in `context/`, including after its own merge and when collecting a
manually merged branch whose archive step was skipped.

`git dispatch --list` replaces browsing main-checkout symlinks. Run it in the root or a repository
checkout. It prints a tab-separated header and one row per task: `repository`, `slug`, `status`
(from line 3), `implementer-session`, and absolute `task-path`. It scans checkouts under the root and
their main checkouts, including undispatched drafts; links are deduplicated. A main checkout outside
the root is discoverable through its worktree, or by running the command in that main checkout.
Drafts without a Checkout or session use `unassigned` for those columns. Listing does not need an
agent executable and does not change files.

`--dry-run` and `--setup-only` print the force-add, commit, and `link: none (dispatch.trackTask)`.
Legacy adoption also prints `unlink:`. The stable `checkout:`, `task-path:`, `cwd:`, `prompt:` and
`exec:` setup summary lines keep exactly the same format; `/dispatch-here` can continue parsing them.

# git collect

```
git collect [--dry-run] [<slug>...]
```

Finishes a dispatch the operator has reviewed: it merges `task/<slug>` and removes what the dispatch left on
disk. By hand that is three steps, and each has a trap:

```sh
git merge --no-ff task/<slug>              # from a checkout on the default branch
git worktree remove <root>/<repo>@<slug>   # silently deletes a task file moved into the checkout
git branch -d task/<slug>                  # measures "merged" against HEAD, so it fails from another branch
```

Until the worktree and branch are both gone, `git dispatch` also refuses that slug again
(`task/<slug> exists without its worktree`).

```sh
git collect                 # what is merged goes; what is finished is listed for review
git collect failed-call     # after review: merge it (--no-ff) and collect it
git collect task/failed-call  # the same: a dispatch is named by its slug or its branch
```

**What counts as a dispatch.** A worktree at `<root>/<repo>@<slug>` on `task/<slug>`, with `<root>` and
`<repo>` resolved exactly as `git dispatch` resolves them (`dispatch.root`, the main checkout, a submodule's
`core.worktree`). A `task/<slug>` branch that no worktree has checked out also counts. Nothing else is
touched or listed: a detached worktree, a worktree on another branch or at another path, a `task/<slug>`
checked out somewhere else, and the main checkout. It works the same from the main checkout or from any of
the repo's worktrees.

**Modes.**
* **No arguments: nothing is merged.** A dispatch already merged into the default branch that passes the
  guards is collected. An unmerged one whose task file says `Finished` or `Author Verified` gets a
  `finished <slug>:` line, naming the task file, how many commits the branch adds, and what still has to
  hold before `git collect <slug>` can take it. That is the operator's review queue. A finished task
  whose worktree is already gone (removed by hand, or registered but missing on disk) is listed as
  `finished` too, with its next step. Unmerged, that step is review and `git collect <slug>`. Merged, it
  is archiving the task file, after which `git collect` deletes the branch. With the branch gone as well,
  nothing is left to collect, and the line says to archive the task file once its work is in the default
  branch. Every other dispatch gets a `skip <slug>:` line naming each reason. Each dangling `context/TASK_*.md` link in the main
  checkout is reported: its task file was already lost with its worktree. It is left in place, never
  deleted. The run exits 0 unless a removal itself failed.
* **Named slugs: merge and collect, all or nothing.** Naming a slug is the operator saying the work is
  accepted. Every check for every named slug runs first. Any refusal, including an unknown slug, exits 1
  with a `refused <slug>: <reason>` line for each, and changes nothing.
* **`--dry-run`:** the root, the default branch, and every merge, removal, deletion, skip and refusal it
  would make. It changes nothing and exits as the real run would. A conflict is found only by the merge
  itself.

The task file's status is read from the files the archived guard (below) finds: one moved into the
worktree, a link from the main checkout into it, or a main-checkout task file whose header names the
checkout. Only line 3 (`**Status: …**`) is read. A moved task file lost with its worktree cannot be
read, so it shows up only as a dangling link.

**The guards.** A dispatch is merged or collected only when every guard that applies to it holds, and all
of them are checked for every dispatch before the first change. None of these depends on whether the
branch is merged, so a dispatch that fails one is never merged:

| Guard        | Holds when                                                                                   |
| :----------- | :------------------------------------------------------------------------------------------- |
| clean        | the worktree has no modified (or staged) tracked file and no untracked file; ignored files do not count |
| archived     | no `context/TASK_*.md` is in the worktree; no `context/TASK_*.md` link in the main checkout leads into it; no regular `context/TASK_*.md` in the main checkout has a header `Checkout:` line naming `<repo>@<slug>` |
| unlocked     | the worktree is not locked (`git worktree lock`), and the current directory is not inside it |

**The task-file guard matters most.** A dispatch that has just started is "merged": its branch is the
default branch's tip. It is also clean, while its worker is running. Merged and clean alone would collect
it and delete the moved task file with it. The task file is the one thing that says the work is still
open. In the worktree, it is a moved task that `git worktree remove` would delete. As a link in the main
checkout, it is the same task seen from the other side, and a link that already dangles into the
worktree's path counts too. As a regular file whose header names the checkout, it is a task dispatched
without `dispatch.moveTask`, or one written for that checkout and not yet dispatched. Only the header is
read, as `git dispatch` reads it, so a body quoting a `Checkout:` line does not count. Archiving the task
file (moving it out of `context/`, into `context/archive/` say) is the operator's last step of review,
and what lets collect go ahead.

**What it does**, for each dispatch it takes, in this order:

1. **Named and not merged:** `git merge --no-ff task/<slug>` in the main checkout, run on your terminal
   exactly as you would run it by hand. Git opens your editor on its default message (`Merge branch
   'task/<slug>'`); save it, edited or not, and collect moves on. Git skips the editor when the output is
   not a terminal (a script, the tests) or under `GIT_MERGE_AUTOEDIT=no`, and git's own output (the
   diffstat, a conflict report) goes straight to you. A message left empty means "don't merge": git stops,
   and collect aborts the merge and stops as for a conflict. A fast-forward is never made, so the merge
   is always its own commit. The main checkout must
   already be on the default branch, with no change to a tracked file and no merge under way; it is
   never switched or stashed for you, and otherwise the slug is refused before anything changes.
   Untracked files in it do not block the merge. **A conflict is aborted** (`git merge --abort`, leaving
   the main checkout as it was before that merge), the run stops and exits 1, and the slugs named after
   it are not attempted. Slugs before it stay collected. Merge that one by hand, then `git collect <slug>`
   collects it as already merged.
2. `git worktree remove <path>`, never with `--force`. If git still refuses, its message is reported, the
   branch is kept, and the run exits 1. A clean worktree that holds an initialized submodule is the usual
   case: git will not remove it, and `--force` would delete the submodule's checkout with it.
3. `git branch -D task/<slug>`. That is safe because the branch is now merged into the default branch:
   every commit on it is already there, so only the label goes away. `-d` would measure against `HEAD`
   and refuse from any other branch.
4. A worktree that is registered but missing on disk has its registration removed, and then its branch is
   deleted. That is `git worktree remove` on the missing path, which touches only that worktree.
   `git worktree prune` would also prune every other missing worktree, dispatches or not. A locked one is
   kept: a lock is how git marks a worktree on media that is not mounted.
5. A `task/<slug>` with no worktree has its branch deleted (after a merge, if named and unmerged). If
   something is still at its path, that is said and left alone.

**Ignored files go with the worktree**: caches, build and test output, a `context/` note. The removal
line counts them (`removed <root>/<repo>@<slug> (3 ignored file(s) with it)`), and `--dry-run` counts
them before anything goes.

Output and exit codes follow `git dispatch`: `git-collect: ...` lines, 1 for a refusal, 2 for a usage
error. A set `GIT_DIR`, `GIT_WORK_TREE`, `GIT_COMMON_DIR` or `GIT_INDEX_FILE` is refused.

**Merged means merged into the local default branch, the opposite of `git cleanup`'s choice.** The
default branch is resolved as `git dispatch` resolves its start point: `dispatch.defaultBranch`, else
`origin/HEAD`'s branch, else whichever of `main` and `master` exists. It is never `HEAD`, so with nothing
to merge the main checkout can be on any branch. `git cleanup` deletes branches merged into *origin's*
default branch, because those branches came from elsewhere and only the remote shows they landed. A
dispatch's branch never leaves this machine: the operator merges it locally, by hand or through collect,
and may not have pushed yet. Checked against `origin`, every dispatch would wait for a push it does not
need, and the worktree would hold its slug in the meantime. Nothing is lost either way: the commits are in
the local default branch.

**What it leaves to the operator.** Reviewing: collect merges only what is named, and lists, never
merges, what merely says it is finished. Archiving task files: where and how a repo archives them is its
own convention, and collect only refuses until it is done. Resolving conflicts. Pushing, remote branches,
and branches other than `task/<slug>` are `git cleanup`'s job, or the operator's.

The root, main-checkout and default-branch resolution is a copy of `git dispatch`'s, not shared code. Each
script here is a single file that works wherever it is copied. `tests/test-git-collect.sh` checks that
both give the same answers for the default root, `dispatch.root`, `origin/HEAD`, `dispatch.defaultBranch`
and a submodule.

# Other resources

* https://github.com/fanquake/core-review
