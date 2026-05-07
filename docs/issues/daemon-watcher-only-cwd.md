# Daemon watcher should watch every configured repo path

## Background

The daemon can index multiple repositories through `repo_paths`, but the file watcher startup path does not pass those same paths to the incremental watcher.

`EntrolyDaemon._start_watcher()` calls `start_incremental_watcher(self._engine)` without a `project_dir`. The watcher implementation defaults `project_dir` to `os.getcwd()`.

## Expected behavior

When daemon state reports a repository as `watching=True`, file changes in that repository should be picked up automatically by the daemon watcher.

For multiple configured repos, each repo should either:

- have its own incremental watcher, or
- be scanned by a multi-root watcher that tracks each configured root.

## Actual behavior

`_index_repos()` can append multiple `RepoState(..., watching=True)` records, but `_start_watcher()` only starts one watcher for the process current working directory.

Relevant source findings:

- `_index_repos()` loops over `self._repo_paths` and marks each indexed repo as `watching=True`.
- `_start_watcher()` calls `start_incremental_watcher(self._engine)` with no `project_dir`.
- `start_incremental_watcher()` uses `project_dir = project_dir or os.getcwd()`.

## Impact

The daemon can report multiple repos as watched even when only the daemon CWD is actually under incremental watch. Users may trust the dashboard and miss changes in secondary repos.

## Proposed fix

Start one watcher per configured repo path, or update `start_incremental_watcher` to accept multiple project roots. Also ensure `RepoState.watching` reflects actual watcher startup success per repo.

