# Standalone dashboard watched repos panel should distinguish proxy CWD from daemon-tracked repos

## Background

The dashboard supports `/api/control/repos`. When a daemon is running, it returns `daemon.state.repos`. When no daemon is running, it falls back to `_standalone_control_status()`.

During validation, the dashboard was running in standalone proxy mode on ports `9377/9378`. The web UI showed only `/Users/johndematteo/Projects/entroly`, because that was the proxy process CWD. A separate MCP workspace listener had already started and synced another repository, but the dashboard did not show it.

## Expected behavior

The watched-repos panel should make the source of repo state clear:

- In daemon mode, show daemon-managed repos.
- In standalone proxy/dashboard mode, either show a clearly labeled single indexed CWD repo or state that daemon-managed watched repos are unavailable.
- If MCP workspace listeners are separate from daemon repo state, the dashboard should not imply that the standalone list is the complete set of watched repos.

## Actual behavior

In standalone mode, `_standalone_control_status()` returns a synthetic one-entry `repos` list:

- `path` is `_runtime_info["repo_path"]` or `os.getcwd()`.
- `watching` comes from standalone runtime metadata.
- It does not consult MCP workspace listener state files.
- It does not consult daemon state because no daemon exists.

## Impact

Users can see "Watched Repos" in the web interface and reasonably assume it reflects all Entroly-watched workspaces. In proxy mode, it only reflects the standalone proxy CWD. This caused confusion when a separate repo was actively synced by the MCP listener but absent from the web UI.

## Proposed fix

Update the control panel and API response to identify standalone repo state as "Current proxy repo" rather than daemon-managed watched repos. Optionally surface MCP workspace listener roots separately if those are intended to be part of the web UI.

