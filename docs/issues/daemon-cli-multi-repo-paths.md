# Daemon CLI should accept and report multiple watched repo paths

## Background

While validating Entroly against a separate Salesforce repository, the web dashboard's **Watched Repos** panel showed only the Entroly repository, even though a workspace listener had been started and synced for the external repository.

Source review shows the daemon model can represent multiple repos: `EntrolyDaemon` accepts `repo_paths`, `_index_repos()` loops through them, stores each as `RepoState`, and `/api/control/repos` reports `daemon.state.repos`.

## Expected behavior

Users should be able to start the daemon with one or more explicit repository paths, for example:

```bash
entroly daemon --repo /path/to/repo-a --repo /path/to/repo-b
```

The dashboard and `/api/control/repos` should then report each configured repo with accurate `watching`, `indexed_files`, `total_tokens`, and `last_sync` values.

## Actual behavior

The `EntrolyDaemon` constructor supports `repo_paths`, but the CLI creates the daemon without passing any repo paths. As a result, daemon mode defaults to `[os.getcwd()]`.

Relevant source findings:

- `EntrolyDaemon.__init__(..., repo_paths: list[str] | None = None)` exists.
- `self._repo_paths = repo_paths or [os.getcwd()]`.
- `cmd_daemon()` does not expose or pass `repo_paths`.

## Impact

The dashboard suggests multi-repo visibility, but users cannot configure it through the documented daemon CLI. This makes the watched-repo panel misleading for users who expect multiple local projects to appear.

## Proposed fix

Add repeatable `--repo` / `--repo-path` CLI options to `entroly daemon`, pass them into `EntrolyDaemon(repo_paths=...)`, validate paths before startup, and document the behavior in README/control panel docs.

