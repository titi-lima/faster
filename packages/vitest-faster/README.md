# vitest-faster

FASTER test prioritization and selection for upstream Vitest. It orders test
files by previous failures and by source changes, checked down to the
functions each test called, then by prior duration and file size. With
`selectAffected` it runs only edited, affected, unknown and failing test files.

The plugin runs the FASTER fork's decision code on Vitest's public extension
points. The code lives in `src/decision`. On the same inputs the plugin makes
the fork's decisions: same files, same order, same tests inside each file,
same selection. `test/faster-compat` in the FASTER repository checks this on every
supported Vitest release.

## Which setup to use

| Your Vitest | Setup | Function-level relevance |
| --- | --- | --- |
| 5.x | [`vitest-faster` plugin](#vitest-5) | yes |
| 4.1.x | [`vitest-faster` plugin](#vitest-41) (or the [fork](#the-fork-vitest-417)) | yes |
| 4.0.x | [`vitest-faster` plugin](#vitest-40) | yes |
| 3.x and older | not supported, [upgrade to 4 or 5](#vitest-3-and-older) | n/a |

Function-level relevance applies to isolated Node projects collecting V8
coverage, exactly as in the fork. See [where it does not apply](#where-function-level-relevance-does-not-apply).

## Installing before the package is published

`vitest-faster` is not on npm yet. Build and pack it from the FASTER
repository, then install the tarball wherever the commands below say
`vitest-faster`:

```bash
pnpm install && pnpm build
pnpm -C packages/vitest-faster pack
```

```bash
npm i -D /path/to/faster/packages/vitest-faster/vitest-faster-0.1.0.tgz
```

## Vitest 5

```bash
npm i -D vitest-faster @vitest/coverage-v8@5
```

```ts
// vitest.config.ts
import { defineConfig } from 'vitest/config'
import { faster } from 'vitest-faster'

export default defineConfig({
  plugins: [faster({ selectAffected: true })],
})
```

Run Vitest as usual (`npx vitest`). Use `npx vitest-faster` instead when you
want to pass `--faster.*` flags.

## Vitest 4.1

```bash
npm i -D vitest-faster @vitest/coverage-v8@4.1
```

The configuration is the same as for Vitest 5.

## Vitest 4.0

```bash
npm i -D vitest-faster @vitest/coverage-v8@4.0
```

The configuration is the same as for Vitest 5. Vitest 4.0 has no
`experimental.vcsProvider`, so `faster.changed: '<revision>'` always uses Git.

## The fork (Vitest 4.1.7)

The FASTER fork replaces Vitest itself and enables FASTER by default. It is no
longer part of the FASTER repository; it remains in its history, last at
commit `3e78239dc`. Its `packages/faster` package is not published; `faster`
on npm is an unrelated project, so never install `npm:faster`. Build and pack
it from that commit:

```bash
node test/faster-compat/scripts/pack-fork.mjs 3e78239dc
```

```bash
npm i -D vitest@file:/path/to/faster/test/faster-compat/.fork/<commit>.tgz @vitest/coverage-v8@4.1.7
```

Configure it with `test.faster`. Keep using it only if you need
`immediateFailureOutput`.

## Vitest 3 and older

Not supported. Vitest 3 runs tests through vite-node instead of the Vite
module runner, and there FASTER recorded no function observations at all; it
would silently fall back to dependency-level relevance. The plugin stops with
an error on Vitest 3 rather than run in that degraded mode.

## Options

`faster(options)` takes the fork's options. A project's `test.faster` overrides
them, so a fork configuration works unchanged once the plugin is added.

| Option | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | `faster(false)` disables FASTER for that project |
| `optimizeFor` | `'dx'` | `'dx'` defers unchanged, unaffected known failures to the end; `'apfd'` keeps them first |
| `changed` | `true` | compare with each test's previous run; a Git revision also adds changes since it; `false` disables change tracking |
| `selectAffected` | `false` | run only edited, unknown, affected and previously failing files (requires `changed`) |
| `priorityFile` | `.faster/priorities.json` | optional producer scores, per file or per test (`file::suite::test`) |
| `immediateFailureOutput` | — | accepted for parity with the fork; the plugin leaves Vitest's reporters unchanged |
| `safety` | `'auto'` | how selection treats files that left their worker in their last run (see below); `'auto'` is `'strict'` on CI and `'fast'` elsewhere |
| `trustedBranch` | the remote's default branch; `false` on CI | with `selectAffected`, skip tests whose changes since their last run all come from this branch (see below); `false` turns it off |

CLI flags (with `npx vitest-faster`): `--faster.selectAffected`,
`--faster.optimizeFor=apfd`, `--faster.changed[=<revision>]`,
`--faster.priorityFile=<path>`, `--faster.safety=strict`,
`--faster.trustedBranch=<branch>`, `--no-faster.trustedBranch`, `--no-faster`. They override every project's
options. `VITEST_FASTER_OPTIONS='{"selectAffected":true}'` does the same
without the wrapper.

### Trusted branch

FASTER compares each test with its own last run, so changes that others
merged into the main branch select tests too, in every checkout, until each
one runs them. `trustedBranch` treats code that matches the main branch as
already tested by its CI.

The plugin uses the branch's remote-tracking ref (`origin/main` for
`main`), which is the code CI ran and costs no network call, and compares the
working tree with its merge base with `HEAD` (while a merge is not yet
committed, with the merge base the merge commit will have). A file that
matches the merge base is on the trusted branch. A test is skipped when:

- every source that changed since its last run, and every file it read that
  changed, is on the trusted branch, and
- every file it imports now, including imports those changes added, is on
  the trusted branch.

A test that has never run is skipped when every file it imports is on the
trusted branch. Any other test is selected as without the option, by
function-level relevance, so the option never selects more tests. Without a
remote-tracking ref nothing is trusted. With `CI` set the default is `false`,
but a branch you set in the configuration applies on CI too, where a build of
that branch itself would trust every file and run nothing; use
`trustedBranch: process.env.CI ? false : 'main'` there.

### Run log

Outside CI, when the history lives in a Git directory, each run appends one
JSON line to `runs.jsonl` in the main worktree's `.git/faster/`, shared by
every worktree, so it survives `git worktree remove`. A line holds:

- the time, the root, and the trusted branch with its merge base;
- how many test files there were, were tracked, were selected, were skipped
  by the trusted branch and were skipped as unaffected since their last run;
- why the trusted branch declined each selected test, counted by reason:
  `changed-off-branch`, `imports-off-branch`, `added-import-off-branch` or
  `import-error`, and the files off the trusted branch that made it decline,
  with how many tests each one held back;
- the files the trusted branch skipped and the sum of their last recorded
  durations;
- the worker count, the files executed and failed, the wall time and how the
  run ended.

### Projects

FASTER applies to each project whose configuration contains the plugin, and
the root configuration must contain it for FASTER's ordering. With inline
projects, use `extends: true` or add `faster()` to each project:

```ts
export default defineConfig({
  plugins: [faster()],
  test: {
    projects: [
      { extends: true, test: { name: 'unit' } },
      { plugins: [faster({ optimizeFor: 'apfd' })], test: { name: 'integration' } },
    ],
  },
})
```

A project without the plugin behaves like `faster: false` in the fork.

## What the plugin changes in your setup

- **Coverage.** Function-level relevance needs V8 coverage. Without your own
  coverage settings, the plugin enables V8 collection only, with no reports;
  temporary files go to Vitest's cache directory. Workers then count function
  calls without block coverage, which is all FASTER reads and cheaper to
  collect; to do so, each project's workers start your V8 provider through
  the plugin's coverage module. With your own V8 coverage settings, reports
  and thresholds work as before. With Istanbul or a custom
  provider, the plugin leaves coverage alone and FASTER uses dependency-level
  relevance, as the fork does.
- **Sequencer.** FASTER orders the files unless you configured
  `sequence.sequencer` yourself. Your sequencer then keeps ordering, and
  FASTER still records history and selects.
- **Runner.** Per-test producer scores install a small runner that extends
  Vitest's default runner. Projects with their own `runner` keep it and skip
  per-test priorities, with a warning.
- **History.** FASTER keeps its own `faster-results.json` and
  `faster-sources.json.br`. The latter holds the hash of every source each
  test file loaded and the functions it called; each source version and
  function model is stored once, and the file is Brotli-compressed JSON, so
  it stays well under a megabyte for suites of hundreds of files. It
  replaces `faster-sources.json` of earlier versions, which is deleted and
  whose history is not carried over. When Vitest's root is the top of a Git worktree,
  they live in that worktree's Git directory (`.git/faster/` in the main
  worktree, `.git/worktrees/<name>/faster/` in a linked one), so each
  worktree keeps its own history and `git worktree remove` deletes it. A
  worktree without history starts from a copy of its old cache-directory
  history if it has one, and otherwise of the main worktree's.
  Anywhere else they stay in Vitest's cache directory. `vitest --clearCache`
  clears them.
- **Escapes.** A setup file runs before your own in each worker and records
  what each test file did outside the worker: processes and threads it
  started, connections to servers the worker does not run, native addons it
  loaded outside `node_modules`, and files it read or checked for through
  `fs`. They go to `faster-escapes.json` next to the history. With
  `selectAffected`, a test that read a file whose content has changed since
  runs like an affected one; so does a test that read a file while the run
  changed it. Tests with the other escapes depend on code the import graph
  cannot see: `safety: 'strict'` runs them, `safety: 'fast'` skips them when
  nothing they import changed and lists them. Past 5000 files (or 1000 other
  escapes) in one test file, the rest count as one such escape. VM pools
  (`vmThreads`, `vmForks`) bind `fs` before any setup file runs, so there
  most file reads are not recorded; processes, threads and connections are.
  `safety: 'off'` removes the setup file and selects by imports alone.

## Where function-level relevance does not apply

The plugin keeps exactly the fork's fallbacks. These use dependency-level
relevance: any change to an imported source marks the test as affected.

- projects with `isolate: false`
- browser mode
- `experimental.viteModuleRunner: false`
- coverage providers other than V8
- changes found through a Git revision (`changed: '<revision>'`)
- typecheck (`*.test-d.ts`) files
- tests and sources without a recorded observation yet (first run, a changed
  dependency graph, a source edited during the run)
